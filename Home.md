Welcome to the esp_iot_rtos_sdk wiki!

More information in [Espressif BBS](http://bbs.espressif.com/)  
   
## Note   

* Update [compiler](http://bbs.espressif.com/viewtopic.php?f=7&t=67) on BBS    
    
* APIs of "esp_iot_rtos_sdk" are same as "esp_iot_sdk"   

* [RTOS SDK APIs Guide](http://bbs.espressif.com/viewtopic.php?f=21&t=416) on BBS    
    
   
  
## Compile  
   
using command： **./gen_misc.sh**  
  
    
## Download  
* eagle.app.v6.flash.bin, downloads to flash 0x00000  
  
* eagle.app.v6.irom0text.bin, downloads to flash 0x40000   
  
* blank.bin, downloads to flash 0x7E000   
  
##View UART
Using GNU Screen:
sudo screen /dev/ttyUSB0 baud_rate

baud_rate is typically 9600 in our examples.
ttyUSB0 can change depending on what usb devices you have plugged in, and in what order you did so, etc. 
   