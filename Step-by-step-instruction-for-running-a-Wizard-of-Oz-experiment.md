# User interface

_Before you can use the user interface make sure that Epi is [connected and started](https://github.com/birgerjohansson/Epi/wiki/Step-by-step-instruction-for-starting-Epi)_


## Step 1: Create an file for your recordings
Create a new file for your experiment. Remember to save the file. There is no autosave features inplemented. Save the files as soon as you recorded anything new.

https://github.com/user-attachments/assets/bf62598d-29bc-499a-b1e4-da939e71b5a3


## Step 2A: Live recording 
To record a movement set each of the channels that you want to record in record mode. Then press the record button and physically move the robot. To play the recorded movement set the channel mode to play. You can record other channels by setting the new channels in record mode and press the record button again. Only the channels in record mode will be stored.

In live recording mode all the motors except the pupil motors are recorded by moving the robot. For the pupil, light and sound the sliders in the user interface must be used.

https://github.com/user-attachments/assets/9ae3084d-17e3-4a16-b66c-f79ee8ff5e41


## Step 2B. Key frame recording
Usually live recording makes the best movements but sometimes it can be hard to get the timing right or impossible to use the sliders (for sound). In this case you can use key frame recording. In this mode you set a time in the sequence and change the sliders of each channel that you want to record. Make sure the channels are in record mode. When you have adjusted the slider to the wanted values you press the set key frame button. This will record the slider values at this time position in the sequence. After this you can move the time slider to another position and create a new keyframe with different channels values. When you play this sequence the values will interpolate between the first keyhole frame and the second key frame. This is useful when recording movement and light changes. If you do not want this interpolation features you can record more keyframes. This is done in the move. First a keyframe and a second key frame is set with the same vales (Lights on). This forces the values to be the same between the keyframe first and second keyframe. Keyframe 3 is set just after key frame 2 making the interpolation very fast (Light off). Keyframe 4 has the same values as key frame 3 (Stay off). The last keyframe makes the interpolation fast (Light on).

https://github.com/user-attachments/assets/1545dbe3-02d7-415a-afe7-7ebe45565237

## Step 3. Running the exeriment

When all the sequence has been recorded and you are ready to run the experiment, you can use the playback view to load the different  sequences fast.

https://github.com/user-attachments/assets/13935b76-5798-42d7-ad14-a841b22d3b6f

## Step 4. Shutdown the robot
Stop the program by pressing stop in the browser. Wait for 15 seconds and then remove the cables from the robot.

https://github.com/user-attachments/assets/461b4d7f-0a01-474b-a60d-908a0a72b35f



