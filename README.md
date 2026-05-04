<div align="center">

# Diaoyi Baobao Codex Pet

Codex-compatible digital pet package for `吊椅宝宝`.

![Contact sheet](runs/d1aoy1bb/qa/contact-sheet.png)

</div>

## Overview

`吊椅宝宝` is a tiny green clover-like digital companion made for the Codex pet feature. The package contains the final pet metadata, transparent animated spritesheet, source generation files, QA contact sheet, validation report, and preview videos.

## Package

Use the files in `codex-pet-package/` as the installable pet package:

```text
codex-pet-package/
  pet.json
  spritesheet.webp
```

The spritesheet is `1536 x 1872`, arranged as an 8 x 9 atlas with `192 x 208` cells.

## Contents

- `codex-pet-package/`: final Codex pet package.
- `runs/d1aoy1bb/final/`: final spritesheet and validation output.
- `runs/d1aoy1bb/qa/`: contact sheet, review report, run summary, and preview videos.
- `runs/d1aoy1bb/prompts/`: generation prompts for the base pet and animation rows.
- `runs/d1aoy1bb/references/`: canonical reference and layout guides.

## Validation

The included validation report marks the spritesheet as OK:

```text
runs/d1aoy1bb/final/validation.json
```

## License

MIT

