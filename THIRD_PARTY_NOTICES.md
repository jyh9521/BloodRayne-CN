# Third-Party Notices

## Noto Sans SC

`src/tool/tool_ui_noto_sc_subset.ttf` is a character subset of **Noto Sans SC**, embedded solely for the Win32 helper UI (`BloodRayneCNTool.exe`) so Simplified Chinese labels render reliably on non-Chinese Windows locales.

Noto fonts are distributed under the **SIL Open Font License (OFL)**:

- [Google Fonts — Noto Sans SC](https://fonts.google.com/noto/specimen/Noto+Sans+SC)
- [Noto Fonts Usage Documentation](https://notofonts.github.io/noto-docs/website/use/)
- [SIL Open Font License](https://openfontlicense.org/)

## Optional `winmm.dll`

`third_party/winmm.dll` is not bundled in this repository by default. If you choose to include it in a custom build, verify its upstream source and redistribution license first, then place the binary at `third_party/winmm.dll` before running `build.ps1`.
