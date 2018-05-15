**Send:** `J1<cr>`

**Expected Response:** `ok<cr>`

**Error Response:** `err<cr>`

### Description

The arm will jog 1 transfer increment towards the target device. This command only works after a ‘G4’ command or a ‘T’ command. If the transfer position is already at the maximum (255) then the command will 
return ‘err<cr>’
