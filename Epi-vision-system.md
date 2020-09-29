Create image for raspberry zero.

Done in OSX.

1. Download and flash a SD Card with raspbian lite.
http://downloads.raspberrypi.org/raspbian_lite/images/raspbian_lite-2019-04-09/2019-04-08-raspbian-stretch-lite.zip
2. Enable SSH server
```
touch /Volumes/boot/ssh 
```
3. Add to config.txt
```
echo 'dtoverlay=dwc2' >> /Volumes/boot/config.txt
```
4. Add to cmdline.txt
```
nano /Volumes/boot/cmdline.txt
```
Add `modules-load=dwc2,g_ether` to cmdline.txt before   dwc_otg..... [ADD HERE] quiet ....

To set HW adresses use `modules-load=dwc2,g_ether g_ether.host_addr=00:22:82:ff:ff:20 g_ether.dev_addr=00:22:82:ff:ff:22`
```
Left = 00:22:82:ff:ff:20 g_ether.dev_addr=00:22:82:ff:ff:22
Right = 00:22:82:ff:ff:30 g_ether.dev_addr=00:22:82:ff:ff:32
```
5. Insert SD card in raspberry pi zero and connect the raspberry pi to a computer using USB.

6. Turn on internetsharing OSX (for internet access to download packages)

(6 Linux: nm-connection-editor set USB device ip4 to shared and set device as local-link)

7. SSH to raspberry pi zero
```
ssh pi@raspberrypi.local
```
8. Add key for uv4l
```
curl http://www.linux-projects.org/listing/uv4l_repo/lpkey.asc | sudo apt-key add -
```
9. Add www.linux-projects.org repo
```
echo "deb http://www.linux-projects.org/listing/uv4l_repo/raspbian/stretch stretch main" | sudo tee -a /etc/apt/sources.list
sudo nano /etc/apt/sources.list
```
Add
`deb http://www.linux-projects.org/listing/uv4l_repo/raspbian/stretch stretch main`

10. Install uv4l
```
sudo apt-get update
sudo apt-get upgrade -y
sudo apt-get install -y uv4l uv4l-raspicam uv4l-raspicam-extras uv4l-server uv4l-uvc uv4l-xscreen uv4l-mjpegstream uv4l-dummy uv4l-raspidisp
```