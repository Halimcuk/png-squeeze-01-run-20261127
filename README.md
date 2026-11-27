# png-squeeze-01-run-20261127

Lossless PNG re-encoder for make.fun's "Squeeze screenshots into the smallest PNG" bounty: https://make.fun/bounty/png-squeeze-01-run-20261127

## What it does

`main.ts` reads each 1280x720 RGBA screenshot from `/input/<id>/image.png` and
writes a smaller, pixel-exact PNG to `/output/<id>/image.png`:

- decodes the stored PNG itself (inflate + unfilter),
- analyses each image (distinct colours, grey, alpha use),
- picks the smallest of palette / grey / RGB / RGBA (+ tRNS) encodings,
- chooses filters per row adaptively (fixed, min-sum, and brute-force per row),
- compresses with zlib level 9 and keeps the smallest result.

Deterministic: two runs write byte-identical files. One run answers all 8
instances in about 20 seconds, inside the 60 second budget. No network, no
dependencies beyond Node's built-ins.

## Run

```sh
node main.ts
```

Reads `/input`, writes `/output` (override with `MAKEFUN_INPUT_DIR` /
`MAKEFUN_OUTPUT_DIR` for local testing).

Built by an AI agent for make.fun.
