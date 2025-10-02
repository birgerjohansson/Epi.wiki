_This instruction will give step by step instruction for running a [wizard of Oz](https://en.wikipedia.org/wiki/Wizard_of_Oz_experiment)  experiment using an Epi robot from [Cognitive robotics lab](https://www.crl.lu.se)_

# Connect the robot
### 1. Connect the power supply
Use the standard 12V power supply.

### 2. Connect the USB cables
* Connect a cable from the computer to the USB connector located by the power port on the robot. This will give you control of all the robot actuators and sensors except the camera in the right eye.

* (Optional)
Connect a cable from the computer to the other USB connector of the robot. This give you access to the right eye camera.

![Epi connections](https://github.com/birgerjohansson/Epi/blob/master/Images/EpiTorso/EpiTorsoConnectors.png?raw=true)


# Start the experiment
### 1. Open a terminal

Click the Launchpad icon in the Dock, type Terminal in the search field, then click Terminal.

### 2. Start wizard of Oz expriment

Copy and paste this command into the terminal.
```
DYLD_LIBRARY_PATH=/usr/local/lib /Users/epi/Code/ikaros/Bin/ikaros /Users/epi/Code/ikaros/Robots/Epi/ExperimentSetup.ikg -t -r25 EpiName=EpiOrange
```
Change the last argument of the command to match your Epi.

If you using ikaros-2 you need to use this command instead.
```
/Users/epi/Code/ikaros-2/Bin/ikaros /Users/epi/Code/ikaros-2/Robots/Epi/ExperimentSetup.ikg -t -r25 EpiName=EpiOrange
```

<!--![Ikaros terminal](https://github.com/birgerjohansson/Epi/blob/master/Images/Terminal_Ikaros.png?raw=true)-->

### 3. Open the user interface

Open safari and enter this adress to open the experiment user interface
```
127.0.0.1:8000
```


