You are here most likely because you receive an error message when you try to connect ANCHPokerCore to your Nintendo Switch.  
Or life is not daijoubu for you today.  

Before you start troubleshooting, you should first understand that there are a few things needed in order for everything to work.  

***

## If you are using sys-botbase:  
  
### A) A stable Wifi connection for both your computer and Nintendo Switch that is on the same Network.  

* `Decent enough signal strength without any random disconnecting for both your computer and Nintendo Switch. ` 
* `Unique IP addresses for both your computer and Nintendo Switch that is inside the same Network.`
* `An open TCP/IP port 6000 for the connection.`
* `Firewall or antivirus software may block connection on port 6000.`
* `Hotels' network may also block connection on port 6000.`
* `If you are unsure, try setting up a network with your phone's Hotspot function and connect both your computer and Nintendo Switch to it.`

### B) Sys-botbase running properly on your Nintendo Switch that is running [Atmosphère](https://github.com/Atmosphere-NX/Atmosphere) customized firmware.  

* `Boot up your Nintendo Switch with custom firmware`
* `Have the "Home" button of your connected Joy-Con light up indicating that sys-botbase is running.`  
![LED](https://user-images.githubusercontent.com/816502/172078166-d21caa5a-c50e-47ed-acae-18e970f88a94.gif)

***

## If you are using USB-botbase:  
  
### C) A proper USB cable that allows data transfer
* `Do not use some shitty cables that only provide charging.`
* `If you are unsure, use the one that comes with the "Nintendo Switch Pro Controller".`

### D) USB-botbase running properly on your Nintendo Switch that is running [Atmosphère](https://github.com/Atmosphere-NX/Atmosphere) customized firmware.  

* `Boot up your Nintendo Switch with custom firmware`
* `Have the "Home" button of your connected Joy-Con light up indicating that USB-botbase is running.`  
![LED](https://user-images.githubusercontent.com/816502/172078166-d21caa5a-c50e-47ed-acae-18e970f88a94.gif)

### E) A correct libusbK driver installed on your computer.
* `Your Nintendo Switch needs to appear in [Device Manager] when power on and connected.`  
![Device Manager](https://user-images.githubusercontent.com/816502/172099694-521da70b-03e9-4b95-9316-6b3bc7ea7e49.png)
***
## Here is the most common connection error that you could get :  
  
### Unable to establish connection!
![Error1](https://user-images.githubusercontent.com/816502/175473083-1f2e5fdc-ff7b-4cab-b74e-e00795bda23a.png)  
This is a general connection error. It usually means part **A)** is not working.

***

### Where are you, my socket 6000?
![Error2](https://user-images.githubusercontent.com/816502/175474273-d06792ab-8958-45c8-bf0e-0e0b6bb81adb.png)  
This is a sys-botbase error. It usually means part **B)** is not working.