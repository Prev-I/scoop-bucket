# Prev-I Scoop bucket

[![Tests](https://github.com/Prev-I/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/Prev-I/scoop-bucket/actions/workflows/ci.yml)

A [Scoop](https://scoop.sh) bucket for [Shareaza (Prev-I fork)](https://github.com/Prev-I/Shareaza),
an unofficial, maintained fork of the Shareaza peer-to-peer client.

## Install

```pwsh
scoop bucket add prev-i https://github.com/Prev-I/scoop-bucket
scoop install prev-i/shareaza-previ
```

The command is `shareaza-previ`, and the Start menu shortcut is "Shareaza (Prev-I fork)".
Read the notes Scoop prints after the install: this copy shares its settings with any other
Shareaza on the machine, so do not install it beside another Shareaza.

Shareaza needs the Microsoft Visual C++ runtime. If it is missing, install it from the `extras`
bucket:

```pwsh
scoop bucket add extras
scoop install vcredist2022
```

## Updates

`bucket/shareaza-previ.json` is generated from each release by the fork's
[`packaging/render.py`](https://github.com/Prev-I/Shareaza/tree/main/packaging), tested by the
fork's packaging workflow, and committed here as part of each release. `scoop update
shareaza-previ` then installs the new version.

## Reporting problems

Problems with installing or removing the package: open an issue here. Problems with Shareaza
itself: [Prev-I/Shareaza issues](https://github.com/Prev-I/Shareaza/issues).

## Licence

`bucket/shareaza-previ.json` comes from [Prev-I/Shareaza](https://github.com/Prev-I/Shareaza)
and is under its licence, GPL-2.0-or-later. The other files are in the public domain (see
`LICENSE`); most come from Scoop's
[BucketTemplate](https://github.com/ScoopInstaller/BucketTemplate).
