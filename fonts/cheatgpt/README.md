# CheatGPT font resources

These five TTF files are copied without modification from the user-supplied
`CheatGPT-fonts.zip`, under `src/main/resources/assets/utilitymod/font/`.

| ESP option | File | Embedded font family |
| --- | --- | --- |
| CheatGPT Interface | interface.ttf | Anthropic Interface Beta 26-303 |
| CheatGPT Heading | heading.ttf | Anthropic Sans Text Light |
| CheatGPT Han | han.ttf | CheatGPT Interface Han |
| JetBrains Mono | numeric.ttf | JetBrains Mono |
| Open Sans | open_sans.ttf | Open Sans |

The supplied attribution and license documents for Interface Han, JetBrains Mono
and Open Sans are retained in `licenses/`. The archive did not include separate
license documents for `interface.ttf` or `heading.ttf`; no license is inferred for
those files from the other fonts' documents.

The Minecraft provider JSON files, emoji texture atlases and build scripts are
not used or executed. Roblox receives a generated single-face font-family JSON
for the selected TTF. It does not support the archive's Minecraft provider-chain
configuration; `CheatGPT Han` is available as a separate selection for Chinese
glyphs, rather than claiming that the original fallback chain is reproduced.

The `xf.gg` script uses these files from `Zhoufuz/assets/main/fonts/`, sharing
`XF_CC/Fonts/` between the main GUI, ESP and dropdown previews. Opening a font
dropdown lazily requests previews with at most two concurrent downloads. During
loading, or on failure, it keeps an available font. Invalid responses are not
cached; selecting or opening the dropdown again permits a retry.
