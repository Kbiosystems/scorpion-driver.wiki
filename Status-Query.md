**Send:** `?<cr>`

**Expected Response:** `<status byte><cr>`

**Error Response:** `err<cr>`

### Description

The status query requests the current run status of the Scorpion instrument. The response returned (`<status byte>`) is a byte value represented as an ASCII character. The potential responses are below.

**0** = Idle (this is the default, non-running state)

**2** = Errored (can be cleared with the **[[Initialize Command|Initialize Action]]**)

**4** = Busy/Running

**16** = No Plates/Run Finished