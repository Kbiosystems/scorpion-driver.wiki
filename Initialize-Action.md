**Send:** `I<cr>`

**Expected Response:** `ok<cr>`

**Error Response:** `err<cr>`

### Description
This command starts the instrument's initialization process. It is recommended that you use this command after opening the serial connection and before starting any new process with the instrument or in cases where the instrument hasn't been used in a long period of time.

_**IMPORTANT:** The initialization command is also used to reset the instrument status in instances where the instrument has entered into an errored state._