# OpenMono Maple

**OpenMono Maple** is a monospace font that fuses [OpenMono](https://github.com/anomalyco/openmono) and [Maple Mono](https://github.com/subframe7536/maple-font), built and published automatically with GitHub Actions (Bash). The fusion pipeline is adapted from [JetBrains Maple Mono](https://github.com/SpaceTimee/Fusion-JetBrainsMapleMono).

![Font Showcase](showcase.png)

## Features

- **CJK completion**: Uses Maple Mono for Chinese and Japanese glyphs while keeping OpenMono's Latin characters, symbols, ligatures, and `cv01`–`cv04` character variants unchanged.
- **2:1 monospace alignment**: Sans-serif monospace design with exact 2:1 CJK-to-Latin width alignment (except in `NR` variants).
- **18 styles**: 9 weights (`Thin` through `Black`) in upright and italic, with optional ligatures, Nerd Font icons, and hinting.
- **Cross-platform**: Distributed as standard TrueType (`.ttf`) fonts for any platform.
- **Automated releases**: Upstream updates are detected, fused, optimized, and published automatically.

## Download

- **GitHub (latest)**: [https://github.com/yecl/Fusion-OpenMonoMaple/releases/latest](https://github.com/yecl/Fusion-OpenMonoMaple/releases/latest)
- **GitHub (preview)**: [https://github.com/yecl/Fusion-OpenMonoMaple/releases/tag/pre](https://github.com/yecl/Fusion-OpenMonoMaple/releases/tag/pre)

## Which one to download

Release archives are named using the pattern `OpenMonoMaple-[NF/XX]-[NR/XX]-[NL/XX]-[HT/XX].zip`:

- `XX`: Placeholder indicating that this option is not enabled.
- `NF`: **Nerd Font** — adds icon glyphs for terminals, code editors, and developer tools (slightly increases file size).
- `NR`: **CN Narrow** — reduces CJK character spacing (breaks exact 2:1 CJK-to-Latin width alignment).
- `NL`: **No Ligatures** — disables ligatures.
- `HT`: **Hinted** — makes rendering more uniform on low-resolution displays (`<= 1080p`), though it may look slightly softer on high-DPI displays.

> If you are not sure which archive to choose, download **`OpenMonoMaple-XX-XX-XX-XX.zip`**.

## Setup

Extract the archive, install the `.ttf` files on your system, and set the font family to `OpenMono Maple` in your editor or terminal.

Example for VS Code (`settings.json`):

```json
{
  "editor.fontFamily": "'OpenMono Maple', monospace",
  "editor.fontLigatures": true
}
```

## Notes

- **Visual Studio**: Set `Text formatting method` to `Ideal` under `Options -> Text Editor -> Advanced`, or font rendering may appear uneven.
- **VS Code ligatures**: Add `"editor.fontLigatures": true` to `settings.json` to enable ligatures, and remove it to disable them.
- **Normal width only**: Only OpenMono's `Normal` width is fused. Its `Condensed` variants do not use a 600-unit advance width, so CJK characters cannot align at a 2:1 ratio.
- **Black weight CJK glyphs**: Maple Mono only goes up to `ExtraBold`, so `Black` and `BlackItalic` use Maple Mono's `ExtraBold` CJK glyphs.
- **Line height**: Line height follows OpenMono (`1.25`), which is slightly tighter than JetBrains Maple Mono (`1.32`).

### Known issues

- Twelve code points in Maple Mono share a glyph with another character: `U+2800` (Braille Pattern Blank), `U+58FF` (`壿`), and `U+1F850`–`U+1F859` (10 sans-serif arrows). FontForge skips these during merging. JetBrains Maple Mono has the same behavior.

## Build Pipeline

1. **Check for updates**: The workflow checks the upstream OpenMono and Maple Mono repositories for new releases and commits. It is scheduled every 5 minutes, but GitHub throttles frequent schedules, so in practice a check runs every few hours. You can also run the workflow manually with `FORCE` enabled to skip the check and force a build.
2. **Fetch, build, fuse, and optimize**: When an update is detected, the workflow fetches OpenMono, builds Maple Mono from source, merges the fonts, and runs optimization steps:
   - OpenMono is built with Anomaly's proprietary Punch editor (not open-source) and commits precompiled fonts directly to its repository. Rather than building from source, the workflow pulls TTF files from the latest release tag (for release builds) or the `dev` branch (for commit builds).
   - Optimization steps: overwrite font metadata, set curve order, generate instructions and hints, add extrema, canonicalize contours and start points, simplify redundant control points, round coordinates to integers, and remove overlapping paths.
3. **Publish**: Successful builds are published to GitHub Releases. Builds from upstream releases are published as `latest`, and builds from upstream commits are published to the `pre` (preview) prerelease tag.

## Deployment

To build and publish this font in your own repository:

1. Create a new GitHub repository and push the contents of this directory to it.
2. In `Settings -> Secrets and variables -> Actions`, add a secret named `GH_TOKEN` containing a Personal Access Token:
   - **Classic token**: grant the `repo` scope.
   - **Fine-grained token**: grant `Contents: Read and write` and `Actions: Read` for this repository.
3. In the `Actions` tab, manually run the `Fuse Fonts` workflow and check `FORCE` to trigger the initial build.

> Note: Fine-grained tokens expire. Once a token expires, automated builds will stop until you replace `GH_TOKEN` with a new token.

## Update Status

Last check for upstream updates:

- Beijing time (UTC+8): <!--BJT_TIME-->2026-12-08 19:11:50<!--BJT_TIME-->
- UTC: <!--UTC_TIME-->2026-12-08 11:11:50<!--UTC_TIME-->

## Credits

- [OpenMono](https://github.com/anomalyco/openmono) — all non-CJK glyphs (based on Iosevka)
- [Iosevka](https://github.com/be5invis/Iosevka) — base typeface for OpenMono
- [Maple Mono](https://github.com/subframe7536/maple-font) — all Chinese and Japanese glyphs
- [Resource Han Rounded](https://github.com/CyanoHao/Resource-Han-Rounded) — base CJK glyphs for Maple Mono
- [Source Han Sans](https://github.com/adobe-fonts/source-han-sans) — base CJK glyphs for Maple Mono
- [Nerd Fonts](https://github.com/ryanoasis/nerd-fonts) — icons for `NF` variants
- [JetBrains Maple Mono](https://github.com/SpaceTimee/Fusion-JetBrainsMapleMono) — fusion pipeline adapted from this project

Built with [FontForge](https://github.com/fontforge/fontforge), [gftools](https://github.com/googlefonts/gftools), and [FoundryTools-CLI](https://github.com/ftCLI/FoundryTools-CLI).

## License

[OFL-1.1](OFL.txt)
