See also the [**Contribution guide**](https://github.com/Manim-Notebook/manim-notebook/blob/main/CONTRIBUTING.md).

Prerequisite: install the VSCode Extension Manager CLI: `vsce` (`npm install -g vsce`)

## Preview local extension changes

See also [the VSCode Getting started docs](https://code.visualstudio.com/api/get-started/your-first-extension#developing-the-extension).

- Open any file of Manim Notebook, e.g. `extension.ts`.
- Press `F5` to build and run. A new VSCode window should open.<br>
  (or: `Ctrl/Cmd + Shift + d` -> `Run Extension`)  
  (or: `Ctrl/Cmd + Shift + p` -> `Debug: Start Debugging`)
- After extension code changes: in the newly opened window: `Ctrl/Cmd + Shift + p` -> `Reload Window`


## Package the extension

In most situations, you won't need this workflow.

- Bump the version in `package.json`
- `vsce package` (select `y`; a `.vsix` file will be created)

You can then install the extension from this package file:
- `Ctrl/Cmd + Shift + p` -> `Extensions: Install from VSIX` > select the `.vsix` file
- Reload window


## Publish Manim Notebook

See the respective [VSCode extension publishing guide](https://code.visualstudio.com/api/working-with-extensions/publishing-extension). In summary,

- Bump the version in `package.json`
- `vsce publish`

Or also see [Auto-increment the extension version](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#autoincrement-the-extension-version), e.g. using `vsce publish minor` or `vsce publish 1.1.0` etc.
