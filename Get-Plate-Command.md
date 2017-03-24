**Send:** `G<cr>`

**Expected Response:** `ok<cr>`

**Error Response:** `err<cr>`

### Description
This command retrieves a plate from **Hotel 1** and places it in the transfer position. It will perform the following actions in order:

1. Takes a plate from **Hotel 1** and moves to the front grippers.
2. Closes grippers and moves the arm to the transfer position.
3. Opens arm grippers and moves the arm to a safe position.

The **[[Get Plate|Get Plate Command]]** command works together with the **[[Return Plate|Return Plate Command]]** to return a plate and retrieve a plate from the next stack. This forms the basic command loop for the Scorpion instrument.