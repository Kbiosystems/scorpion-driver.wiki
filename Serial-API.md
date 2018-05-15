### _Notes_

_`<cr>` = carriage return._

_**Hotel 1** refers to the plate stacker hotel furthest from the gripping arm._

_**Hotel 2** refers to the plate stacker hotel nearest to the gripping arm._

## Port Configuration

The serial port connection needs to be configured as follows:

* **Baud Rate:** 9600
* **Data Bits:** 8
* **Parity:** none
* **Stop Bits:** 1
* **Flow Control:** none

## Requests

The Scorpion API has two types of requests: **Commands** and **Querys**.

### Commands

Commands tell the instrument to perform a specified movement or other action. A command that is successfully sent to the instrument is responded to immediately with `ok<cr>`. Commands that are invalid or unsuccessfully sent to the instrument are responded to with `err<cr>`.

After a command is sent you can query the instrument for its status using the **[[Status Query|Status Query]]**, until the instrument is no longer busy, before sending the next action command. 
_**IMPORTANT:** It is recommended you wait 200-500 ms after sending the command before you query the instrument for its status. This gives the instrument time to update its status internally._

The following is a list of the currently supported commands. Click on the link to be taken to a page describing the command purpose and how to use it.

* **[[Initialize|Initialize Command]]**
* **[[Get Plate|Get Plate Command]]**
* **[[Return Plate|Return Plate Command]]**
* **[[Finish/Plate Away|Plate Away Command]]**
* **[[Prime Stack (lidded mode)|Prime Stack Command]]**
* **[[Set Transfer Position|Set Transfer Position Command]]**
* **[[Set Arm Safe Position|Set Transfer Position Command]]**
* **[[Set Arm Speed|Set Arm Speed Command]]**
* **[[Set Drop Position|Set Drop Position Command]]**
* **[[Set Plate Height|Set Plate Height Command]]**
* **[[Set Mode|Set Mode Command]]**
* **[[Test Transfer|Test Transfer Command]]**
* **[[Jog to Target|Jog to Target Command]]**
* **[[Jog to Home|Jog to Home Command]]**
* **[[Abort|Abort Command]]**

### Queries

Queries are used to request information from the Scorpion instrument regarding its current state. A query that is successfully sent to the instrument will respond with the requested information. The format of this information depends on the query sent. Queries that are invalid or unsuccessfully sent to the instrument are responded to with `err<cr>`.

The two most important queries are the **[[Status Query|Status Query]]** and **[[Error Query|Error Query]]** as they will be used most frequently during normal operation of the instrument. A full list of queries is below.

* **[[Firmware Version Query|Firmware Version Query]]**
* **[[Status Query|Status Query]]**
* **[[Error Query|Error Query]]**
* **[[Transfer Position Query|Transfer Position Query]]**
* **[[Safe Position Query|Safe Position Query]]**
* **[[Arm Speed Query|Arm Speed Query]]**
* **[[Drop Position Query|Drop Position Query]]**
* **[[Plate Height Query|Plate Height Query]]**
