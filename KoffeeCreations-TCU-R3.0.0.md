# Introduction R3.0.0
This page contains the setup, installation and operation of the KoffeeCreations Transmission Controller Revision 3.0.0

## Initial Setup
Start by connecting your Controller to your computer and loading the latest TransControlV3_FirmwareV2.ino contained in the /Firmware/Developent/TCU/ directory of this repository into your Arduino IDE (Or Arduino Create). In the Upper section of the code you will find your basic settings along with a breif description of what that setting controls here we will break down these basic settings.

### Basic Settings
You should be looking at a section of code that looks like the below code snippet
`/*######################################*/`
`/*########### Basic Settings ###########*/`
`/*######################################*/`

`const int cylinders = 8;                //Number of cylinders used for Tach Signal calibration.`
`const int vssteeth = 40;                //Number of teeth on VSS ring (40 for 4L60 and 4L80)`

`const double USRPM = 3200;              //What RPM is our base upshift?`
`const double DSRPM = 1200;              //What RPM is our base downshift?`

`const int HUSRPM = 5100;                //What RPM do we UpShift at when in "SportMode"`
`const int HDSRPM = 3200;                //What RPM do we DownShift at when in "SportMode"`

`const int HSTSPEED = 20;                 //Speed we shift into 1st (In SportMode)(Only If using SpeedMode or if we Lose Tach Signal)(Downshift ONLY)`
`const int HNDSPEED = 30;                 //Speed we shift into 2nd (In SportMode)(Only If using SpeedMode or if we Lose Tach Signal)`
`const int HRDSPEED = 50;                 //Speed we shift into 3rd (In SportMode)(Only If using SpeedMode or if we Lose Tach Signal)`
`const int HTHSPEED = 60;                 //Speed we shift into 4th (In SportMode)(Only If using SpeedMode or if we Lose Tach Signal)`

`const int STSPEED = 10;                 //Speed we shift into 1st (Only If using SpeedMode or if we Lose Tach Signal)(Downshift ONLY)`
`const int NDSPEED = 20;                 //Speed we shift into 2nd (Only If using SpeedMode or if we Lose Tach Signal)`
`const int RDSPEED = 30;                 //Speed we shift into 3rd (Only If using SpeedMode or if we Lose Tach Signal)`
`const int THSPEED = 50;                 //Speed we shift into 4th (Only If using SpeedMode or if we Lose Tach Signal)`

`const double basePressure = 0.22;       //Base shift pressure range 0-0.5 (Inverted) 0 being full hard (Line pressure) 0.5 being full soft (50% line pressure)`

`const int tcCurve = 100;                //How fast do we engage and disengage the TC Lockup Clutch (Lower is faster)`
`const double rgear = 4.10;              //What is our Rear end gear?`
`const int trpm = 747;                   //How many tire revolutions per mile? (You can find a chart online for this.)`

`const int Mdelay = 500;                 //delay in Milliseconds between Manual mode shifts (Prevents double shifts)`
