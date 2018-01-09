### Introduction:
QR is short for Quick Response.

There are many online QR code generators:
1. http://www.qr-code-generator.com/
2. https://www.the-qrcode-generator.com/

And barcode generators as well:
1. https://barcode.tec-it.com/en/Code128?data=ABC-abc-1234
2. https://www.barcodesinc.com/generator/index.php

### Availing an existing Package:
Qr code detected with the help of camera has to be scanned and the information decoded.(Camera feed has to be provided to the scanner code.)

It requires the zbar package(for linux) which can be downloaded from:
https://sourceforge.net/projects/zbar/
This downloads the zip-folder: zbar-0.10.tar.bz2
(Extract the contents into the home directory)

### Installing zbar package:
Use the following commands:
- sudo apt-get install python-qrtools
- sudo apt-get install libzbar-dev
If pip is not installed, install pip from root:
- sudo su
- apt install python-pip	(for python 2)
- apt install python3-pip	(for python 3)
(install both the above if not sure)
Finally,
- sudo pip install zbar

### Compiling the library and running the code:
Execute the following commands

$ git clone https://github.com/rportugal/opencv-zbar.git

$ cd opencv-zbar

$ cmake .

The output is something like this:
-- The C compiler identification is GNU 4.8.4
-- The CXX compiler identification is GNU 4.8.4
-- Check for working C compiler: /usr/bin/cc
-- Check for working C compiler: /usr/bin/cc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++
-- Check for working CXX compiler: /usr/bin/c++ -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Configuring done
-- Generating done
-- Build files have been written to: /home/radha/opencv_qr

$ make

$ ./zbar_opencv

### Note:
Problems in detecting qr code? Refer this: http://www.qrcode.com/en/howto/trouble.html

### Observations and Conclusions:
1. QR Code detection is possible irrespective of orientation, however, barcode detection needs to be approximately perpendicular. 
2. Shadow on the QRcode/barcode does not hamper detection unless it is very, very dark.
3. Since the same zbar library detects both QR codes and barcodes, there is no longer a requirement of running parallel nodes.
4. The optimum size of QR code is a 1.1cm x 1.1cm square(including a white boundary of 1mm on all sides). The range of detection is 2.5 cms to 10.5 cms.

