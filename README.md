# Utaea's Scoop Bucket

[![Tests](https://github.com/Utaea/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/Utaea/scoop-bucket/actions/workflows/ci.yml)
[![Excavator](https://github.com/Utaea/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/Utaea/scoop-bucket/actions/workflows/excavator.yml)

Personal [Scoop](https://scoop.sh) bucket for **滴答清单 (Dida365)** and **TickTick** (64-bit, 32-bit, ARM64), automatically updated via GitHub Actions.

## Usage

Add the bucket:

```pwsh
scoop bucket add utaea https://github.com/Utaea/scoop-bucket
```

Install Dida365 (Chinese domestic version) or TickTick (International version):

```pwsh
scoop install utaea/dida365
scoop install utaea/ticktick
```

## Included Apps

| App | Description | Architectures |
| :--- | :--- | :--- |
| `dida365` | 滴答清单 (Dida365) Windows Client | 64bit, 32bit, arm64 |
| `ticktick` | TickTick Windows Client | 64bit, 32bit, arm64 |
