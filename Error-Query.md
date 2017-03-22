**Send:** `E<cr>`

**Expected Response:** `E<##><cr>` where `<##>` is the error number

**Error Response:** `err<cr>`

### Description

The error query requests information regarding the current error being experienced by the Scorpion instrument. This query should follow a **[[Status Query|Status Query]]** that returns an "Errored" result. The `<##>` returned will be a numeric value represented in ASCII. The associated error meaning can be found below.

**0** = None

**3** = Arm Up Error

**4** = Arm Down Error

**6** = Plate Transfer Back Error

**7** = Arm Home Error

**8** = Lift Home Error

**9** = Conveyor Jam