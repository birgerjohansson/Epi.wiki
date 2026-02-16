_**These instructions are additional and not recommended for most users.**_

It is possible to adjust the robot setup as you need by modifying the underlying Ikaros framework https://github.com/ikaros-project/ikaros. It has modules for communication using YARP, MIDI and also over socket.

It is also possible to connect to the Wizard of Oz setup using an HTTP request.

### Trigger a recorded motion using HTTP requests

This can be done by making an HTTP request to the ikaros web server. 

`http://127.0.0.1:8000/command/SR.trig/X/0/0`

X is the sequence. 0 Is the first sequence. 

The local IP number 127.0.0.1 can be replaced by an assigned network IP.


### Controlling the motors/leds/sound directly using an external software using HTTP requests

To get direct control of the motors you need adjust the internal_control parameter for the SequenceRecorder in the /Robots/Epi/ExperimentSetup.ikg file. Setting the internal_control to 1 disable feedback from the motors and the sliders in the webUI is active instead. Changing the 6 channels to 1 will activate the sliders instead of physical movements of the robot head.

You can change the slider parameter using an HTTP request

`http://localhost:8000/control/SR.positions/X/0/VALUE`

X is the channel.

		0 = Neck tilt
		1 = Neck pan
		2 = Left eye
		3 = Right eye
		4 = Pupil left
		5 = Pupil right
		6 = Left arm joint 1 (from body)
		7 = Left arm joint 2 (from body)
		8 = Left arm joint 3 (from body)
		9 = Left arm joint 4 (from body)
		10 = Left arm joint 5 (from body)
		11 = Left hand
		12 = Right arm joint 1 (from body)
		13 = Right arm joint 2 (from body)
		14 = Right arm joint 3 (from body)
		15 = Right arm joint 4 (from body)
		16 = Right arm joint 5 (from body)
		17 = Right hand
		18 = Body
		19 = Eyes (r)
		20 = Eyes (g)
		21 = Eyes (b)
		22 = Eyes (int)
		23 = Mouth (r)
		24 = Mouth (g)
		25 = Mouth (b)
		26 = Mouth (int)
		27 = Sound

`http://localhost:8000/control/SR.positions/0/0/30`
Will make the robot tilt its head 30 degrees.

`http://localhost:8000/control/SR.positions/21/0/0.5`
Will set the blue channel for the eyes to half.

https://github.com/birgerjohansson/Epi/assets/512943/801425f4-af92-406f-b7ae-8408931b41fd
### Adding your own audio files

1. Copy you new audio files to /Users/epi/Code/ikaros-2/Robots/Epi/Sounds/
2. Add the new files to the soundOut module in /Users/epi/Code/ikaros-2/Robots/Epi/EpiMinimal.ikg. This is done by adding or replacing the sounds parameter.

```
	<module
	    class = "SoundOutput"
		name = "SoundOutput"
		sounds  = "Sounds/NewSound1.mp4, Sounds/NewSound2.mp3, Sounds/NewSound2.wav"
	/>
```

### Send text for Epi to say
`http://localhost:8000/command/EpiSpeech.say/0/0/hello_there._what_time_is_it_today`
Will make Epi say: Hello there. What time is it today

The http text needs to be URL-encoded or you could use the _ instead of spaces in the text.

### Using the camera of the robot's eyes
Grabbing the camera stream is possible from an external software. There are two ways of doing this.

**1. Get the camera stream from the raspberry Pi’s mounted in the eyes.** The server providing the stream is the UV4L. More information about the stream can be found at https://www.linux-projects.org/

Left eye

`http://192.168.10.2:8080` 

Right eye. To use the right eye, a second USB cable needs to be connected to the robot.

`http://192.168.30.2:8080` 


**2. Get a snapshot image from the ikaros system using an HTTP request.**

RGB image in data:image/jpeg;base64 format

`http://localhost:8000/update?data=Epi.LeftEye%23EYE.RED%2BGREEN%2BBLUE%3Argb`

RGB image in data:image/jpeg;base64 format

`http://localhost:8000/update?data=Epi.LeftEye%23LOW_INTENSITY.OUTPUT%3Agray`

* Starting fadecandy server (only ikaros-2) *

Manually start the fadecandy server. 

`/Users/epi/Code/fadecandy/server/fcserver `
 
