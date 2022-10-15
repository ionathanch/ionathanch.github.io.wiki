## Writing control characters
To copy character `0x0n`:
- Powershell: `"($[char]n)" | clip`
- Unix shell: `echo -e "\xn" | xclip -selection clipboard`
- On Linux: `Ctrl-Shift-u n`

## Displaying Unicode in Windows terminals
Run `chcp.com 65001`
([details](https://ss64.com/nt/chcp.html)).

## Disabling middle-click to paste
From https://unix.stackexchange.com/a/277488:
1. Install `xsel`, `xbindkeys`, `xdotool`
2. In `~/.xbindkeysrc`, add:
   ```
   "echo -n | xsel -n -i; pkill xbindkeys; xdotool click 2; xbindkeys"
   b:2 + Release
   ```
3. Add `xbindkeys` to `.zprofile` and run `source .zprofile`
