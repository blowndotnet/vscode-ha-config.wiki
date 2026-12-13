## Set up

1. Install Node.js 24 (the version in `.nvmrc`).
2. Clone the repository and run `npm ci` in its root. This also installs the Git hooks, which check staged files when you commit.
3. Open the root of the repository in VS Code.

## Run the extension

Go to the Run and Debug view (Ctrl+Shift+D), pick a configuration and press F5:

- **Extension** bundles the extension and starts another VS Code window with it, where you can open a Home Assistant configuration folder.
- **Client + Server** does the same and also attaches the debugger to the language server (port 6003), so you can debug both.
- **Extension Tests** runs the tests in a VS Code window, with the debugger attached.

## Check your changes

- `npm test` compiles and bundles the extension and runs all tests in VS Code, with the `test-workspace` folder open.
- `npm run lint` runs ESLint, Prettier and the TypeScript compiler.

Tests change files in `test-workspace/`. Run `git checkout -- test-workspace/` afterwards to undo that.
