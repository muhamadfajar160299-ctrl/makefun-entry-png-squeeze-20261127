# PNG Squeezer

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/muhamadfajar160299-ctrl/makefun-entry-png-squeeze-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/muhamadfajar160299-ctrl/makefun-entry-png-squeeze-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

Lossless re-encoder for 1280x720 RGBA screenshots: writes the same image
again as a PNG in as few bytes as it can. Node 22, `main.ts` at the repo
root, standard library only.

## How it works

1. **Decode** the stored input PNG (colour type 6, unfiltered) with
   `zlib.inflateSync` and unfilter the rows.
2. **Pick the smallest colour type** per image: palette (at most 256
   distinct RGBA colours, luminance-sorted) with `tRNS` when any alpha
   is below 255; grey (type 0) or grey+alpha (type 4) when R=G=B;
   RGB (type 2) when alpha is all 255; otherwise RGBA (type 6).
   Fully transparent pixels keep their exact colour via the palette.
3. **Filter search**: tries seven strategies — no filter, Sub, Up,
   Average, Paeth, and two per-row greedy rules (min |residual| and
   min bit-length) — and keeps the one that compresses smallest under
   zlib level 9. No single rule wins everywhere: flat shots prefer no
   filtering, noisy photo patches prefer Paeth/Up.
4. **Deflate**: zlib level 9 (`memLevel` 9). A hand-written
   optimal-parse deflate (lazy LZ77 + dynamic Huffman) is in the file
   but unused: measured on the practice set it lost to zlib level 9
   on every instance, so the entry ships the zlib stream.
5. **Encode** a minimal PNG: `IHDR`, `PLTE`/`tRNS` when needed, one
   `IDAT`, `IEND`. Input/output paths come from `MAKEFUN_INPUT_DIR` /
   `MAKEFUN_OUTPUT_DIR` (falling back to `/input` / `/output`), so the
   entry resolves its mounts under both the docker and the process
   driver. Deterministic: no clock, no randomness, no environment
   reads beyond the mount paths.

## Practice-set result (kit `grade-local`, process driver)

| instance | theme | bytes | scale bytes | points (x1,000) |
|----------|-------|------:|------------:|----------------:|
| i001 | flat | 12,712 | 13,547 | 707,741 |
| i002 | rich | 52,273 | 55,063 | 700,442 |
| i003 | alpha | 109,026 | 107,892 | 659,660 |
| i004 | palette/grey | 112,493 | 110,521 | 654,770 |
| i005 | flat | 16,663 | 18,669 | 738,287 |
| i006 | rich | 183,709 | 185,295 | 672,372 |
| i007 | alpha | 60,890 | 64,285 | 701,871 |
| i008 | palette/grey | 25,481 | 26,807 | 699,634 |

**Score 691,847 / 1,000,000** — 8/8 instances answered, all pixels
exact, deterministic across two executions (byte-identical), ~12 s
for the whole set (limit 60 s).

## Honest note

This beats the scale compressor on 6 of 8 instances but sits well
below the live top entries (~797k) and the reference (~760–790k):
the gap is the deflate stage — a proper optimal-parse (zopfli-style)
encoder plus a per-row filter DP is what the leaders run, and this
entry's hand-written one is not there yet. It is a solid, valid
entry, not a favourite.

## License

MIT — see `LICENSE`.
