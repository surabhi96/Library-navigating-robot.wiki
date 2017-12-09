QR is short for Quick Response.

Qr code detected with the help of camera has to be scanned and the information decoded.(Camera feed has to be provided to the scanner code.)

It requires the zbar library(for linux) which can be downloaded from:
https://sourceforge.net/projects/zbar/

Extract the contents into the home directory

Execute the following commands

$ git clone https://github.com/rportugal/opencv-zbar.git

$ cd opencv-zbar

$ cmake .

$ make

$ ./zbar_opencv

This code is able to detect a qr code of size 1.7X1.7 cm accurately 

Problems in detecting qr code? Refer this: http://www.qrcode.com/en/howto/trouble.html
***
