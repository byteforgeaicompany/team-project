# Desktop test status

## Verified command sequence

Run the renderer build first, then launch the test script through Electron:

```powershell
npm run build:renderer
npx electron scripts/test-desktop.cjs
```

`npm run build:renderer` completed successfully (exit code 0; `built in 13.58s`).

## Latest desktop-test result

The Electron test printed `TYPE_LENGTHS 6 12` and the greeting
`Привет, Тест! Чем могу помочь?`. It then failed in the renderer with:

```text
Uncaught TypeError: Cannot read properties of null (reading 'textContent')
TEST_FAILED Error: Script failed to execute, this normally means an error was thrown. Check the renderer console for the error.
```

The run was interrupted before the wrapper recorded the test command's exit
code, so that exit code is unavailable. The observed `TEST_FAILED` means this
attempt did not pass; it reached the renderer and failed while reading
`textContent` from a null value.

A previous direct invocation with `node scripts/test-desktop.cjs` failed before
the test checks because plain Node's `require("electron")` did not provide
`app`. Use the Electron launch command above instead.