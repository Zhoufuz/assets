# Roblox font files

Raw TTF copies for `Zhoufuz/xf.gg`. `manifest.json` records byte sizes and SHA-256
hashes; the files do not contain executable scripts.

- `cheatgpt/`: the five unchanged fonts migrated from `Zhoufuz/xf.gg`, including
  the supplied attribution/license documents. See `cheatgpt/README.md`.
- `SoftRoundCJK.ttf`: decoded from the existing
  `cheatgpt/v1/fonts/SoftRoundCJK-9ae2e3002585.ttf.lzma2` using raw LZMA2 with a
  1 MiB dictionary. Its 6,168,744 bytes and SHA-256 match that resource's decoded
  manifest entry. The compressed file and pinned manifests remain unchanged.
- `Monaco.ttf`: unchanged from `sametexe001/luas`, `fonts/Monaco.ttf`.
- `Minecraftia.ttf`: unchanged from `LuckyHub1/LuckyHub`, `Minecraftia.ttf`.
- `zekton_rg.ttf`: unchanged from `LuckyHub1/LuckyHub`, `zekton_rg.ttf`; the xf.gg
  option keeps its existing `Tahoma` label for configuration compatibility.

Silkscreen continues to use its existing Roblox font asset. This repository does
not claim ownership or grant additional rights to third-party fonts.
