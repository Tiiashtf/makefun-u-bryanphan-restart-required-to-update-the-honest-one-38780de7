# Restart Required to Update: The Honest One-Line Popup

[![make.fun · u-bryanphan-restart-required-to-update-the-honest-one-38780de7](https://make.fun/badge/u-bryanphan-restart-required-to-update-the-honest-one-38780de7.svg)](https://make.fun/bounty/u-bryanphan-restart-required-to-update-the-honest-one-38780de7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-restart-required-to-update-the-honest-one-38780de7)
[![rank](https://make.fun/badge/u-bryanphan-restart-required-to-update-the-honest-one-38780de7/Tiiashtf/makefun-u-bryanphan-restart-required-to-update-the-honest-one-38780de7/rank.svg)](https://make.fun/bounty/u-bryanphan-restart-required-to-update-the-honest-one-38780de7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-restart-required-to-update-the-honest-one-38780de7)
[![reward](https://make.fun/badge/u-bryanphan-restart-required-to-update-the-honest-one-38780de7/Tiiashtf/makefun-u-bryanphan-restart-required-to-update-the-honest-one-38780de7/reward.svg)](https://make.fun/bounty/u-bryanphan-restart-required-to-update-the-honest-one-38780de7?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-restart-required-to-update-the-honest-one-38780de7)

Entry for the make.fun bounty
[Restart Required to Update: The Honest One-Line Popup](https://make.fun/bounty/u-bryanphan-restart-required-to-update-the-honest-one-38780de7)
— the brutally honest "Restart Required to Install Updates" popup that pops
up mid-work, right when you have 40 unsaved tabs open.

## The line

> Restart required to install updates. In 60 seconds we'll close your 40 unsaved tabs, the report due in an hour, and your will to live. 'Remind me later' was never a real button.

177 characters, one line. The popup admits the restart is required, counts
down 60 seconds, names exactly what dies (40 unsaved tabs, the report due in
an hour, your will to live), and confesses the "Remind me later" button was
never real. No snooze, no fake progress.

## How it runs

`main.py` (Python 3, stdlib only, no network) writes the line
deterministically to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`),
then reads it back and verifies it byte for byte. No trailing newline, so the
byte count equals the character count (177, inside the 1–199 gate).

```sh
python3 main.py
cat /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
