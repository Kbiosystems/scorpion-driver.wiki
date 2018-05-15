**Send:** `J2<cr>`

**Expected Response:** `ok<cr>`

**Error Response:** `err<cr>`

### Description

The arm will jog 1 transfer increment towards the home position. This command only works after a `G4` command or a `T` command. If the transfer position is already at the minimum (0) then the command will return `err<cr>`
