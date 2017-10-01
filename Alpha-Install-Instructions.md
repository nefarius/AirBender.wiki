# Prerequisites
* You need Windows 8.1 or later.
* Only the DualShock 3 is currently supported.
* It's recommended you check if you own a [compatible Bluetooth dongle](../Compatible-Bluetooth-Devices) first.
  * As a rule of thumb if you own an up-to-date [Bluetooth 4.x USB dongle](https://www.amazon.com/s/ref=nb_sb_ss_i_2_11?url=search-alias%3Delectronics&field-keywords=bluetooth+4.0+usb+adapter&sprefix=bluetooth+4%2Celectronics%2C221) which isn't ordered from some dubios Chinese cheapo site you should be fine. Some criminally cheap devices claim to be up-to-date but in reality have some ancient crusty 2.x chip built in which may or may not survive my drivers. You have been warned.
* **Important:** I don't have a pairing utility ready yet, your DualShock 3 **needs** to be paired to the dongle you wanna use. Currently this can only be achieved if you had the controller and dongle working with the ScpToolkit before.

# Driver Installation
* Plug in the dongle you'd like to use.
  * **Important'** once you swap the driver, any device paired to this particular dongle will lose connection so if you rely on this dongle to connect your mouse, keyboard, headset and so on **do not use it!** Use a dedicated one for your experiments. You have been warned.
* Fire up Windows Device Manager:

![](https://lh3.googleusercontent.com/-C-MI-yl4PeI/WdDVo7QrJbI/AAAAAAAAAWM/Gr-L4Ha47Os3a0dYAqawIFZeCfYRou-xACHMYCw/s0/vmware_2017-10-01_13-44-12.png)

* Locate your Bluetooth device:

![](https://lh3.googleusercontent.com/--n02KtKZOUQ/WdDVqLJEvEI/AAAAAAAAAWQ/DMA3Z50gN1kBrTz3A1zyfr2uJjIokgR_QCHMYCw/s0/vmware_2017-10-01_13-43-34.png)

* Optionally verify the Hardware ID for compatibility:

![](https://lh3.googleusercontent.com/-09SGmfX8s5g/WdDWt72nvtI/AAAAAAAAAWg/d1dyNrBfXbI7AsRBlb3V5ySGPouvQ9avACHMYCw/s0/2017-10-01_13-51-19.png)

* Update the driver:

![](https://lh3.googleusercontent.com/-dmDu9mrPGLg/WdDls-hSkAI/AAAAAAAAAW0/eROH9aFx4LUQmfDnAAW81oc-SuLtID-FgCHMYCw/s0/2017-10-01_14-55-15.png)

* Browse my computer for driver software:

![](https://lh3.googleusercontent.com/-J_t7V8tJL4k/WdDl9wKntqI/AAAAAAAAAW4/MacGVHEIO24MudaaAK6fHAnnPDbRLTJygCHMYCw/s0/vmware_2017-10-01_14-56-23.png)

* Navigate to the location you extracted the driver too:

![](https://lh3.googleusercontent.com/-Xdnaa3tPCPA/WdDmE0b-fkI/AAAAAAAAAW8/ZH5WDgtG2SUSI5jTulZ3jeqpqFz8JaVjQCHMYCw/s0/vmware_2017-10-01_14-56-51.png)

* Let the driver install:

![](https://lh3.googleusercontent.com/-3uql63mblyI/WdDmLKG-GbI/AAAAAAAAAXA/cA9OmHGhZ6cFoD8kREIPOB8KQRgY-kZ2QCHMYCw/s0/vmware_2017-10-01_14-57-16.png)

* It should succeed:

![](https://lh3.googleusercontent.com/-6VjBQAFQ0do/WdDmO5ZiZBI/AAAAAAAAAXE/yotAGh0DaNcVS6uequxoN8rhvrok3k2xgCHMYCw/s0/vmware_2017-10-01_14-57-31.png)

* The driver information should've changed after the installation:

![](https://lh3.googleusercontent.com/-JFAZKIW2t_s/WdDmUqreSOI/AAAAAAAAAXI/tx96jYxLzXgbEEKQO_ixhPdUPFuIaku7ACHMYCw/s0/vmware_2017-10-01_14-57-54.png)

# Emulation Driver Installation
For the software to do something useful you need to [download](https://github.com/nefarius/ViGEm/releases) and [install](https://github.com/nefarius/ViGEm/tree/master/Sys/ViGEmBus#manual-installation) ViGEm. This will present the wireless DS3 as a wired DualShock 4 to the system.

# Sokka Server
Now launch the `SokkaServer.exe` which handles communication with the Bluetooth host driver. Once running press the PS button on your DS3 and let it connect. Done.

![](https://lh3.googleusercontent.com/-kEeNdemmdOg/WdDqJoX1i6I/AAAAAAAAAXU/T4z7oOLcA10prDkBuWeJ-N68MZ2Ph9wiwCHMYCw/s0/vmware_2017-10-01_15-14-14.png)