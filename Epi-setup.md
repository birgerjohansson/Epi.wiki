_If you are using one of the Epi robot kits from [Cognitive robotics lab](https://www.crl.lu.se) these instructions has already been applied._
1. Install libusb using brew (used to control the LED on Epi).

`brew install libusb`

2. Configure the network device (eyes) that shows up when plugging in Epi. 

Set manual IP on the devices:

LeftEye 

```
192.168.20.1
255.255.255.0
```

RightEye

```
192.168.30.1
255.255.255.0
```

3. [Complie a modified Dynamixel SDK ](https://github.com/ROBOTIS-GIT/DynamixelSDK).

MacOS instructions:
```
git clone https://github.com/birgerjohansson/DynamixelSDK.git
cd DynamixelSDK/c++/build/Mac
cmake .
make
sudo make install
```
Not tested for other OS (findDynamixel.cmake might need to be updated)
