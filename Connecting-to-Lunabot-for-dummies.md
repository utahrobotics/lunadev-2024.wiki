The simplest process for connecting to Lunabot involves connecting to it under the same router, *after* the `lunabot` program has been initiated. To simplify the process, `Lunabase` (our mission control software) automates this process. As such, the only additional software you need to start and connect to `lunabot` is `Lunabase`, which can be downloaded [here](https://github.com/utahrobotics/lunadev-2024/releases/tag/L-v0.1.1). Place it in its own folder as the application will generate several files.

Assuming you have downloaded it, run the application (run `Lunabase.console` instead of just `Lunabase`) and follow these steps:  
![image](https://github.com/utahrobotics/lunadev-2024/assets/38180553/015a982e-bd6a-4fbb-9edf-6a4a9f9e5091)  
1. Click Lunaportal  
![image](https://github.com/utahrobotics/lunadev-2024/assets/38180553/b38ae28c-5865-4387-a5d1-9daed91c4b03)  
2. Configure the address (if you are connected to the same router as Lunaserver, you do not need to change it. The password for the router is just the default shown on the bottom of the router).  
3. Click Connect  
![image](https://github.com/utahrobotics/lunadev-2024/assets/38180553/0f9f0ad9-47af-49be-b551-33d87ab09631)  
4. If you see the above screen, you are done! If not, copy the stuff displayed in the console and send to me.  
5. Press Back to Menu  
6. Click Lunabase  
![image](https://github.com/utahrobotics/lunadev-2024/assets/38180553/9f2bc983-9df6-4fa7-b4d6-4fbd6906eef7)  
7. Verify that it says Connected in the top left  

The easiest way to control `lunabot` is with a PlayStation controller. The right joystick controls the drive and steering. The D-Pad up and down control the arm, and triangle and cross control the bucket. If you do not have a controller, the on-screen controls work as well. The click to drive square emulates a joystick. If you click on it, your cursor will act as a joystick centered around the center of the square. If your cursor leaves the square, the square will stop controlling `lunabot` and you must click on it again. Do note that the sliders for the arm and bucket do not currently work.