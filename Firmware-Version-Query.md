**Send:** `V<cr>`

**Expected Response:** `V<version><cr>`where `<version>` is a string representation of the firmware version

**Error Response:** `err<cr>`

### Description

The firmware version query requests the current version number of the Scorpion instrument. The firmware version number will be returned as a string in the format "V0.00"