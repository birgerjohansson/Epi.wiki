### Simulate robot
It is possible to simulate the robot using argument simulateRobot=true. It also possible to simulate the vision system by setting simulateVision=true. 

### Checklist for troubleshooting: 

1. If Ikaros outputs a lot of lagging. Disconnect the robot and reboot the computer. Make sure the [low latency](https://github.com/birgerjohansson/Epi/wiki/Set-low-latency-serial-communication) is set for the FTDI driver.
2. If Ikaros can not connect to cameras make sure the IP is set for the [network device for each camera](https://github.com/birgerjohansson/Epi/wiki/Epi-setup).
3. If Ikaros can not connect or outputs lagging. Check cables. 
4. If Ikaros can not power up servo make sure the power is connected and the right USB connector (left) is used.
5. If you can not connect to the robot make sure the EpiName parameter is correct. EpiName=EpiBlue
6. If pupils is not working the plastic gear may need to be replaced. If you hear a clicking sound this is most likely the problem.
7. If the sound is not outputted on the robot make sure the sound settings is set to USB on sound settings for your operation system.
8. If you have flickering LEDs check the cables.
9. If you want to run the Ikaros system in simulation mode use parameter simulateRobot=True. This feature may be renamed ot removed.