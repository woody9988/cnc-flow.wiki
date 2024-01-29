# CNC-Flow Documentation

## Description
Software for setting up CNC jobs and sending GCODE (Marlin 2.x based)

Being a hobbyist playing with my CNC, I'd often forget the sequence I needed to follow to setup a cut/job. For instance, I would get the spindle set to X:0 Y:0 Z:0 but forget to issue "G92 X0 Y0 Z0" and then start running the GCODE. I'm sure you can guess how well that turned out.
So, I wanted to write some software that had a checklist and I could tick off the steps as I went to ensure everything was set correctly before sending the GCODE. The other part that annoyed me was I didn't know how far along a job was. Yes, I did have lines and percentage, but I wanted to know what Z height the spindle was at and Marlin doesn't stream back its coords, so i fixed that with just following whats being sent to the CNC via the GCODE.

## Installation
The EXE is standalone and can just be run. You need to have "db.sqlite" and the "assets" folder in the same directory for everything to render/work.

## Usage
![pic1](https://github.com/woody9988/cnc-flow/assets/17785262/f30d6cea-2b34-4df7-b407-811ce2b6b1f2)

### COM Port & BAUD
You will need to manually set the COM port and the BAUD rate the first time, when you exit the application, all settings are saved.

### Jogging
The ARROWs are for jogging the spindle around, the steps are as follows:
0.1mm
1mm
10mm
100mm

This can also be done using a keyboard by putting the cursor in either the 4 way (X/Y) or the up/down (Z) and using the keyboard arrow keys.
Just pressing an arrow key will only jog it 0.1mm, to move 1mm or 10mm use the following key combinations:
0.1mm = just Arrow keys alone
1mm = SHIFT + Arrow key
10mm = Ctrl + Arrow key
100mm = Alt + Arrow key

You can use TAB and SHIFT+TAB to move between X/Y or Z.

### Home
Home buttons for X, Y & Z are on the top left.

### Get Current Position
Will send M114 to get the current position

### Machine Coordinates
In Marlin 2.x, I have enabled a lot of the CNC features including "CNC_COORDINATE_SYSTEMS" to make use of the different "Workspaces".
**NOTE:** Marlin has (as far as I know) no way to report what the current workspace is, so when changing workspaces, the current button will highlight which command/workspace was sent. If the application closes and starts again, it will assume it's on Machine Coordinates, when Marlin might actually be on Workspace 3. If this happens, just click on Workspace 3, it will send the GCODE to change and the button will then update to reflect.

### Feed rates
The XY & Z feed rates are for movements only, nothing to do with processing GCODE jobs.
Numbers are in mm/min.

### Emergency Stop
Big STOP button sends M112. It's then up to Marlin to do the rest.

### Console
The console on the right side will show the communications over the COM port (ie, commands sent/received).
You can manually send GCODE commands at the bottom and click SEND or press ENTER
The UP/DOWN arrow keys will allow you to scroll through previously sent commands.
You can also Save or Clear the console.

## Options
![image](https://github.com/woody9988/cnc-flow/assets/17785262/6c3aed54-f810-470e-890c-a503aa18c135)

### Use GCODE Coordinates
By default, the application will listen for any XYZ coordinates sent and update the main screen, but Marlin often doesn't like to stream this, so ticking this box will use the XYZ coordinates from the GCODE commands being sent to the spindle. Remember that Marlin has a buffer of commands, so it while the spindle might be at X100 Y100 Z10, the GCODE has sent the next 10 commands to be processed and be reporting on the 10th/last command to enter the buffer, so its not accurate, its more about giving an indication of where its at.

### Log to Console
When running GCODE, all GCODE commands both sent and received can logged to the Console on the right side of the application. Untick to turn this off.

### Log to File
When running GCODE, all GCODE commands both sent and received can logged to a file on the local disk. This can be useful for reviewing later on if a problem arises so you can see what commands were sent and received.
Files are stored in the same directory as the EXE and use the format: "job_<datetime>.log"

### Default Checklist
This is the checklist to open when the application starts up.

### Serial Sleep Timer
This is to add a small delay between sending commands. Depending on the board and how fast it is at receiving commands, it might need a small delay added. This is in seconds.
1.0 = 1 second
0.5 = 500 milliseconds
0.05 = 50 milliseconds
0.005 = 5 milliseconds
I don't suggest going below 1ms.

## Checklists

### Dropdown Menu
New - Create a new Checklist
Load - Load an existing Checklist
Reset - Resets an active Checklist so all boxes are "grey".

### New Checklist
The idea behind checklists is to setup a flow or process for the job you are trying to do. 
For Example
1. Load GCODE file
2. Home X, Y & Z
3. Set X0 Y0 Z0
4. Run the loaded GCODE



Checklists can have a maximum of 16 "steps".


Cancel - Exits the Checklist Wizard without saving anything
Finish - Exists and saves
Next - Moves to the next Step
Back - Moves back to the previous Step


The first page allows you to set a Title/Name for the checklist. Clicking Next gets you onto "Step 1".

Each Step is the same format, just with different options per Step.

When finished creating the Checklist, click on Finish to save it.

#### Status
Enabled or Disabled
Whether a Step will populate the list on the main page or not.

#### Different Step Options
![image](https://github.com/woody9988/cnc-flow/assets/17785262/93aa55f3-d263-4a41-87d9-dcc6a3449c63)

##### Open GCODE
This will allow you to open a dialog box to select the GCODE file you want to send.
**NOTE:** You don't select the GCODE file here, this is just a template for when you are on the main screen, you can select the GCODE file you want.

##### Run GCODE
This starts streaming the "Loaded" GCODE.

##### Send GCODE
This allows you to write/send a specific GCODE command to send.
EG: "G92 X0 Y0 Z0"

Button Text - Text you want displayed on the button
GCODE - What GCODE command you want to send
Description - Allows for a more detailed description of the button.

**NOTE:** The command to send should NOT be in quote.

![image](https://github.com/woody9988/cnc-flow/assets/17785262/d39e2ab2-0e86-4809-aa6a-fe344b594683)
![image](https://github.com/woody9988/cnc-flow/assets/17785262/8d8de1f9-a5c7-4afc-814b-3bea9f05b06e)
![image](https://github.com/woody9988/cnc-flow/assets/17785262/96935b8f-59f0-4f72-b280-2c609819540e)

##### Note
This is a note to remind you to do something like "Turn on Spindle" or "Turn on shop vac". No commands are needing to be sent, but it's a reminder that you need to do something before you move onto the next Step.

### Load Checklist
Select which Checklist you want to use and click on Load, this will remove the existing Checklist and load the new one.

### Delete Checklist
Deletes the selected Checklist.