# etainfont
Étain is a SMuFL-compliant OpenType music font inspired by Parisian music engraving from around 1800.

<img src="/Screenshot.png" alt="Étain sampler page: a passage from Reicha's Études op. 30, time signatures, notes, rests, accidentals, articulations, ornaments and dynamics" />

---

## Installation

Manual installation:

1. Copy `Etain.otf` and `EtainText.otf` to `~/Library/Fonts/` (macOS) or `%LOCALAPPDATA%\Microsoft\Windows\Fonts\` (Windows) or `~/.fonts` (Linux)
2. Copy `Etain.json` to:
   - macOS: `~/Library/Application Support/SMuFL/Fonts/Etain/`
   - Windows: `%LOCALAPPDATA%\SMuFL\Fonts\Etain\`
   - Linux: `$XDG_DATA_HOME/SMuFL/Fonts/Etain/`
3. Restart your notation app
4. Select Etain as the music font in your notation app

If the `SMuFL/Fonts/Etain` folder does not exist, create it. The folder name has to be written without the accent.

On Windows, if the fonts do not show up in your notation app, right-click both `.otf` files and choose Install.
