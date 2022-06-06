# On your Nintendo Switch :
First and foremost,  

*  **You absolutely need a Nintendo Switch that is capable of running unsigned code.**  
To be more specific, you need a Nintendo Switch that could run the [Atmosphère](https://github.com/Atmosphere-NX/Atmosphere) customized firmware.

![System Version](https://user-images.githubusercontent.com/816502/172077426-0b635d21-da90-4ed8-827e-9da8ab978014.png)
![Atmosphère](https://user-images.githubusercontent.com/816502/172077152-ce8a6eff-87f6-417e-8308-84425224225f.png)

Please make sure your Nintendo Switch could properly boot into the custom firmware before proceeding.  

***  

Next,
  
* **You will need [sys-botbase](https://github.com/olliz0r/sys-botbase) or [USB-botbase](https://github.com/Koi-3088/USB-Botbase) installed.**  
This allows ACNHPokerCore to communicate with your Nintendo Switch. In turn, allowing you to manipulate the game's memory.

![LED](https://user-images.githubusercontent.com/816502/172078166-d21caa5a-c50e-47ed-acae-18e970f88a94.gif)

If the installation is successful, you should see the **Home button** of your connected Joy-Con lights up during the custom firmware boot up.  
This indicates sys-botbase or USB-botbase is running.
***  
# On your PC :
* **You will need to download and install the x64 .NET 5.0 Desktop Runtime from [Microsoft](https://dotnet.microsoft.com/en-us/download/dotnet/5.0/runtime)**

![.NET](https://user-images.githubusercontent.com/816502/172087333-eabf5e59-6c13-4290-82b5-4db2f3657683.png)
![Install](https://user-images.githubusercontent.com/816502/172087528-e78c9a6a-0896-4065-8fef-dc526a7d588b.png)

Please make sure it is the **Desktop Runtime** that you are installing.  
You might need to restart your PC after the installation.

***

* **Download ACNHPokerCore from [HERE](https://berichan.github.io/GetNHSE/?org=MyShiLingStar&proj=ACNHPokerCore&projurl=https://github.com/MyShiLingStar/ACNHPokerCore) and unzip it**

![file](https://user-images.githubusercontent.com/816502/172088223-ca2e6f7e-22d8-47d2-8f7b-d2bfc626f836.png)

You should find the executable file (.exe) inside the folder.

***

## Extra for [USB-botbase]

* You will need to install the libusbK driver by using [Zadig](https://zadig.akeo.ie/)
1. Turn on your Nintendo Switch and connect it to your PC with a USB cable. (Make sure you are booting the custom firmware.)
2. Run Zadig and select [Options] > [List All Devices].  
![Options](https://user-images.githubusercontent.com/816502/172099003-0492fce9-c7af-46a0-9310-254be2f12ae8.png)
3. Find [Nintendo Switch] on the dropdown menu.
4. Select [libusbK] then [Replace Driver]/[Install Driver].  
![Replace](https://user-images.githubusercontent.com/816502/172099325-6dcee7f1-572b-44dd-a1cc-9d9571dce554.png)
5. Open the [Device Manager] and make sure that [Nintendo Switch] appears under [libusbK USB Devices].  
![Device Manager](https://user-images.githubusercontent.com/816502/172099694-521da70b-03e9-4b95-9316-6b3bc7ea7e49.png)
