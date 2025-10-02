_This is the standard user interface for running a [wizard of Oz](https://en.wikipedia.org/wiki/Wizard_of_Oz_experiment) experiment using an Epi robot from [Cognitive robotics lab](https://www.crl.lu.se). With this user interface you can record movement of the robot and adjust the lights in the eyes and mouth. You can also play audio during the movement._

![Standard user interface](https://github.com/birgerjohansson/Epi/blob/master/Images/Safari_Ikaros.png?raw=true)

## User interface areas

* Control area of the user interface

* Channel control of the robot

* View of the recorded sequence

* Visualisation of the robot

* Control area of the system interface

<img width="2000" alt="Safari_Ikaros_control_areas" src="https://github.com/user-attachments/assets/8b1d3efe-66c5-411a-a9e7-a7c7801b3476" />

### Control area of the user interface
_In this area you can load files, control the sequence._

* File control, create, open and save files with multiple motion sequences. Warning! Make sure not to overwrite a file. No warning is given if a name has the same name.
* Sequence control, each file loaded using the file control contains multiple sequences. Use the dropdown menu to change the current used sequence or user the buttons to rename a sequence or clear the data in a sequence.
* Playback control. The navigation control in order left to right: Go to start, go to previous key frame, stop, play, pause, record, go to next key frame, to start, loop the sequence between start selection to end selection. The playback control is also showing the current time in the sequence. More advanced buttons are placed to the right of the time display. From right to left: Create key frame at current time, remove keyframe at current time, set selection start, set selection end, trim the sequence between selection start and end, delete everything between selection start and selection end (avoid using this feature). 

<img width="2000" alt="Safari_Ikaros_control_area_user_interface" src="https://github.com/user-attachments/assets/bc4e600d-baa1-4c2c-b4ba-b76bbeb091e7" />

### Channel control
_In this area you can control each of the channels._

* Channel mode, sets the mode each channel. Right to left. Lock (Lock the value of the channel), Play (play the recorded sequence), Record and pass through (outputs the same value as input). 
* Playback control, Slider for each channel. Lights, sound and pupil motor is controlled using the sliders the rest is control using manual feedback onto the robot. The sound slider triggers a sound in vector. -1 = No sound. 

<img width="2000" alt="Safari_Ikaros_control_area_channels" src="https://github.com/user-attachments/assets/f8884476-4f31-49d1-b09c-7fdf3d7d8623" />

### Sequence view
_This area is showing how the values change in the sequence. For long sequence this view is disabled due risk of lagging the browser._

* Time slider, can be used to go back and forth in the sequence.
* Time stepper, can be used to step back and forth in the sequence. It can also be used to extend the sequence with recording using key frames.

<img width="2000" alt="Safari_Ikaros_control_sequences_view" src="https://github.com/user-attachments/assets/c1f0d27b-5905-41ac-a979-c13965dc6385" />

### System control
At the very top of the webpage is the controls for the underlying Ikaros system.

* View chooser, to the left you can navigate between different views. There is one record view and one playback view but you can define your own views.
* **Inspector** of the Ikaros, on the right you can watch logs from the Ikaros system, edit the views or see statistics. Here is also where you can shut down the system. Warning. In Ikaros 2 you can not restart Ikaros using the web interface instead you must manually start Ikaros from the terminal.

<img width="2000" alt="Safari_Ikaros_control_area_system" src="https://github.com/user-attachments/assets/3a3690bc-15ea-4c12-9128-1ac4ddb8aaf1" />
