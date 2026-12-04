# Desktop test status

Command: `node scripts/test-desktop.cjs`

The command exited with code 1 before desktop test checks ran. At
`scripts/test-desktop.cjs:12`, it threw
`TypeError: Cannot read properties of undefined (reading 'setName')` because
plain Node's `require("electron")` did not provide `app`.

The result of the desktop functionality checks is unknown: this run did not
reach them. This does not establish that the tests passed or that an
application assertion failed.