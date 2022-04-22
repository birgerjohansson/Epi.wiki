To run and conduct a [wizard of Oz](https://en.wikipedia.org/wiki/Wizard_of_Oz_experiment) experiment the following command can be used.

From Build directory:

`../Bin/ikaros ../Robots/Epi/ExperimentSetup.ikg -t -r25 -p`

Connect to ikaros using a browser: 

`127.0.0.1:8000`

This experiment will let the user record movement, LEDs and sounds of the robot. The sequences recored can later be triggered. 

To record motions use the "record view" and to trigger recored motions use the "trigger view". 

The recorded motions are stored in /Robots/Epi/motion_sequence.json. Be carful not the override the file!