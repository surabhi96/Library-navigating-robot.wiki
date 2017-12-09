QR is short for Quick Response.

Qr code detected with the help of camera has to be scanned and the information decoded.(Camera feed has to be provided to the scanner code.)

It requires the zbar library(for linux) which can be downloaded from:
https://sourceforge.net/projects/zbar/

Extract the contents into the home directory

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

This code is able to detect a qr code of size 1.7X1.7 cm almost instantaneously 

Problems in detecting qr code? Refer this: http://www.qrcode.com/en/howto/trouble.html
***
