
## Local Development

Prerequisite: install `vsce` (`npm i -g vsce`)

**Install locally**

After making changes:

1. Bump the version in `package.json`
2. `vsce package` (select `y`; a `.vsix` file will be created) 
3. `cmd+shift+p` -> "Extensions: Install from VSIX" > select the `.vsix` file
4. reload window

<br />

---

[Alternative](https://code.visualstudio.com/api/get-started/your-first-extension):

- open `src/extension.ts`
- to run the extension in a new window: `F5`  
    (or: `cmd+shift+d` -> `Run Extension`)  
    (or: `cmd+shift+p` -> `Debug: Start Debugging`)
- after extension code changes: in that opened window: `cmd+shift+p` -> `Reload Window`

<br />

---

To publish, bump the version in `package.json` and 

`vsce publish`
