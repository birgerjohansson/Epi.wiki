# Create image for raspberry zero

1. Use Raspberry PI manager to install Raspberry PI OS lite (32Bit). Enable SSH server and set the network name to LeftEye.local. and RightEye.local.

2. Add to config.txt
```
echo 'dtoverlay=dwc2' >> /Volumes/boot/config.txt
```
3. Add to cmdline.txt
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
ssh pi@righteye.local
```
8. Add key and repo for uv4l (www.linux-projects.org)
```
curl https://www.linux-projects.org/listing/uv4l_repo/lpkey.asc | sudo apt-key add -
echo "deb https://www.linux-projects.org/listing/uv4l_repo/raspbian/stretch stretch main" | sudo tee /etc/apt/sources.list.d/uv4l.list
```
8B. Additional settings for uv4l. (https://www.linux-projects.org/uv4l/installation/)
```
sudo rpi-update
echo /opt/vc/lib/ | sudo tee /etc/ld.so.conf.d/vc.conf
sudo ldconfig
```
9. Install uv4l
```
sudo apt-get update
sudo apt-get upgrade -y
sudo apt-get install -y uv4l uv4l-raspicam uv4l-raspicam-extras uv4l-server uv4l-uvc uv4l-xscreen uv4l-mjpegstream uv4l-dummy uv4l-raspidisp
```
10. Set static IP
```
sudo nano /etc/dhcpcd.conf
```
Add:
(LeftEye)
```
interface usb0

static ip_address=192.168.20.2/24
static routers=192.168.20.1
static domain_name_servers=8.8.8.8
```

(RightEye)
```
interface usb0

static ip_address=192.168.30.2/24
static routers=192.168.30.1
static domain_name_servers=8.8.8.8
```
11. Change raspberry pi zero settings
```
sudo raspi-config
```
Change:
```
Host: RightEye
Camera on
SPI ON
```

12. Change the settings of the uv4l
```
sudo nano /etc/uv4l/uv4l-raspicam.conf 
```
Change the following parameters

### Raspberry zero 2 settings

```
##################################
# raspicam driver options
##################################
encoding = h264
width = 1280
height = 720
framerate = 45 
...
### image settings options:
iso = 800
exposure = fixedfps
flicker = off
awb = auto
imgfx = none
shutter-speed = 100
```

### Raspberry zero 1 settings
```
##################################
# raspicam driver options
##################################
encoding = h264
width = 640
height = 640
framerate = 45 
...
### image settings options:
iso = 800
exposure = fixedfps
flicker = off
awb = auto
imgfx = none
shutter-speed = 100
```


13. Reboot

14. Set static IP on computer for network device RNDIS/Ethernet Gadget
```
192.168.20.1 (LeftEye)
192.168.30.1 (RightEye)
```

Connect to uv4l server to test the configuration
```
http://LeftEye.local:8080 
http://RightEye.local:8080
```


More information can be found at https://github.com/thagrol/Guides/blob/main/ethernetgadget.pdf
