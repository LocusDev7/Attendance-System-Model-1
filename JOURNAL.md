---
Title: Radio Frequency Card Scanner
Author: locusdeveloper7
Description: A simple custom RF card scanner to check for access level.
Created On: 8/4/2026
---

# October 30th: Project Start!!

I began the project with the goal of creating a custom card scanner that could check if a student is present to class -- AKA an attendance system. The first thing I really had to think about was the type of microcontroller I was going to use, one that is strong enough to support WIFI, Memory, and Pin Configurations. So, the one that I landed with is the ESP32-S3. While I know that this microcontroller is overused in many projects, I think it is relatively simple to understand without having to introduce any complexity, and the manufacturers provide a generously comprehensive datasheet.

To think things through, I need to list what are of importance in this project. Specifically speaking, what goes into actually making these circuit boards work. I compiled a simple rundown of what needs to be added into the project to have a FUNCTIONAL microcontroller -- Just the microcontroller by the way! This does not include the other sensors and whatnot.

* ESP32-S3 Microcontroller
* USB-C Connector
* Voltage Regulator
* Crystal Oscillator (for precise timings)
* Electrostatic Discharge Protection (ESD)
* Boot and Reset Switches
* And external pins for debugging

The ESP32-S3-WROOM-1 <br>
<img width="447" height="447" alt="image" src="https://github.com/user-attachments/assets/e3c7764b-cce8-4977-8ade-b726e783c7c6" />

For the RFID module, I was thinking of using this model - the RC522.
<img width="600" height="510" alt="image" src="https://github.com/user-attachments/assets/dc5e95bf-3e14-4655-a9e5-f7938d9c53a2" />


I think that this is enough for the day. Tomorrow, I will begin working on the USB-C and Voltage Regulator! Two very important parts of the microcontroller.

**Total time spent: 10m**

# October 31st: USB-C and Voltage Regulator Created!

Small but important checkpoints! These two parts did not take long to create. 

## USB-C
The USB-C was straightforward, but I did include a small and easily unnoticed component in the schematic - a polyfuse. And you may be wondering...what in the world is that? A bomb? Basically, a polyfuse is this component that increases its resistance when the current gets VERY high or there is excess heat.

<img width="622" height="622" alt="image" src="https://github.com/user-attachments/assets/282db22d-3c93-47cd-af8e-5837552c53a3" />

## Voltage Regulator
For the voltage regulator, I went with the AP2112K-3.3 because it is considered the standard and recommended. But the other reason why it is used is because the ESP32-S3 can require 350-500mA using WIFI and Bluetooth, but this regulator provides a stable 600mA current, well above the required threshold. Also, the IC is compact and small enough to not take up too much space.

<img width="696" height="584" alt="image" src="https://github.com/user-attachments/assets/58b1e425-5458-497e-b2ae-52832cebde3a" /><br>

**Total time spent: 30m**

# November 15th: Added a Charging Circuit

Sooo...I am back. School got in the way. Yes lots of homework. But AP Calculus is not bad at all!

## Charging Controller
Anyways, picking up where I left off. I had remembered I finished working on the USB-C and Voltage Regulator, so I thought it would make logical sense to include some type of charging system in order to make the PCB standalone - this is for classroom attendance after all and wouldn't standalone be cooler? Plus, it would allow the instructor to put it anywhere in the classroom that seems appropriate. 

<img width="666" height="538" alt="image" src="https://github.com/user-attachments/assets/85763dda-d45d-48f0-8665-631bced02cb3" />

This part was recommended by Google because I didn't know what was recommended for the ESP32-S3 specifically. As I read the datasheet, I was intrigued. Apparently, it allows for both Lithium-ion and USB charging. So the idea of having two types of power sources was an immediate excitement boost! This component wasn't too bad to connect together as I just used their reference schematic. But...I did try and managed to understand how it works, just so I don't mess anything up.

**Total time spent: 30m**

# November 20th: Starting the RF layout...
This radio frequency stuff is starting to stress me out. First, I did not realize how difficult this truly would be. And second, there is soooo much math involved to the point where it's not funny. Also, I just learned that a small inaccurate value could mess up the whole thing.

Okay, so, I downloaded a premade MFRC522 symbol from SnapEda, and it made things a little easier because I have a component that is a little familiar since I was going to use KiCad's one and only PN5120A0HN1, but its documentation was a bit difficult to understand.

This is my current progress

<img width="647" height="728" alt="image" src="https://github.com/user-attachments/assets/7ad5c683-b41f-4361-8aaf-29d241ac53d8" />

Update later on in the session. This is the result with the help of Google Gemini.
Note: I manually put the parts together and did not have AI do it for me.

<img width="611" height="719" alt="image" src="https://github.com/user-attachments/assets/869c39dc-9a56-416f-a018-d4d91f4c0a7c" />

**Total time spent: 1h10min**

# November 21st: RF Update!!!! & Extra Additions

This is the BIGGEST breakthrough! Alright, I was using Gemini, and it recommended this website that could help me choose the specific values for the RF layout. All I need to do now is to come up with the dimensions for the PCB. Nothing to out of the ordinary, just something that is large enough to scan a card and also hold the important electronics on one side. 

I really didn't do much schematic design for today. Rather, I was more focused on understanding how the RF system works.
So, apparently there are three sections in the RF circuit.

1. EMC Filter
   - Prevents high frequency harmonics
2. Matching Circuit
   - Tunes to the exact required frequency
3. And Antenna
   - Creates the magnetic field

Quality Factor Definition: A ratio that defines how much energy a resonator stores compared to how much energy it loses per radian of oscillation.

A higher Q-Factor focuses the energy to a specific frequency while a lower lets a wide range of frequencies pass through.
According to the [AN1445 Antenna Design Guide](https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/nfc/3055/1/AN1445-2010%20-%20Antenna%20design%20guide%20for%20MFRC52x,%20PN51x,%20PN53x.pdf), the desired Q-Factor for the MFRC522 is about ~35.

Equation:

<img width="175" height="123" alt="image" src="https://github.com/user-attachments/assets/ee571c8a-0471-4a6b-a7f0-2025c65c0e7c" />

Obviously, this equation is crazy to solve right now without understand what the values are, so I used this website found on Google: [Antenna Generator Tool](https://antennagenerator.com/tool).

These is what the generated schematic looks like in the website. The values in the image are not final since I need to adjust based on the board dimensions.

<img width="810" height="432" alt="Screenshot 2026-11-21 193116" src="https://github.com/user-attachments/assets/75d742f2-2c41-4daa-8b13-b6e6a0ca7f74" />

**Total time spent: 1h30m**

# December 6th: Schematic Finished!!!!!!!

Okay, I know I have been gone for a while, but I have spent most of my night finishing up the schematic and including a couple of new features. 
As I mentioned before, school has been taking a large amount of my time, so every bit of progress is important.

In the event the ESP32 every loses wifi connection, I added this real time clock so that the logging for student attendance does not get lost and the time is accurate.

<img width="421" height="471" alt="image" src="https://github.com/user-attachments/assets/3cee9cd7-108c-481a-912c-7432d73114c1" />

This battery level sensor was a last minute addition because I asked Gemini if there was a way to do this and I stumbled upon this component. Nothing too special here.

<img width="575" height="394" alt="image" src="https://github.com/user-attachments/assets/67ed271c-894e-42d0-93de-d0b143aa95cd" />

And finnalllly, this was the last component I added. This RGB LED is primarily used so that the user can know what is occurring when the card is scanned.

For example:
* Green = Logged/Identified
* Yellow = Processing/Debugging
* Red = Error/Denied

<img width="540" height="514" alt="image" src="https://github.com/user-attachments/assets/e998064e-237b-4e51-930f-f91d21d12198" />

Final Completed Schematic
Sorry if the quality is bad, I don't know how to upload a high quality image. I had spent a lot of time rechecking the component and value selections to ensure that there would be no issues during the manufacturing process and also to verify that nothing electrically disastrous would happen.
<img width="1237" height="878" alt="Screenshot 2026-12-06 193714" src="https://github.com/user-attachments/assets/81b152df-6ce7-407d-b09c-f575bc39600e" />

**Total time spent: 3h30m**

# December 8th: LOCKED IN!!! MASSIVE UPDATE

I cannot begin to express how happy I am to see the project come together. After school today, I thought it might be a good idea to get started on the PCB design and while I was initially confused as how to start with the copper loop; I managed to actually do it.

I started with assigning the footprints to each component in the schematic, which took me a decent amount of time, considering that I also had to go online and download the 3D model for some components that KiCad did not support/provide.

<img width="1919" height="1031" alt="Screenshot 2026-12-08 162726" src="https://github.com/user-attachments/assets/bee1b746-3444-47df-8aab-f6b49bdc0ca5" />

This was what the window looked like with all the components randomly placed.

<img width="1439" height="774" alt="Screenshot 2026-12-08 180253" src="https://github.com/user-attachments/assets/cfed739f-308c-403f-a045-5baa6f9d9170" />

I spent a lot of time trying to find any sort of plugin or generator that could create the copper loop for me with precise values. It did take me over an hour but I stumbled upon this website: [Coil Calculator](https://daskalakispiros.com/weblab/coil-calculator)

I matched the exact values form the Antenna Calculator website and I got this:

<img width="599" height="826" alt="image" src="https://github.com/user-attachments/assets/bcff943f-b5b7-4ff1-8814-a410f77d0193" />

The following two screenshots are the board layout I envision when the project is completed.

PCB View:

<img width="967" height="638" alt="Screenshot 2026-12-08 204254" src="https://github.com/user-attachments/assets/de04bfdf-142c-48d3-93d7-a9c67533550f" />

3D View:

<img width="1439" height="773" alt="Screenshot 2026-12-08 204318" src="https://github.com/user-attachments/assets/8b16d800-9514-4a8f-bcd3-ed6e22bd45e4" />

**Total time spent: 4h**

# December 9th: Little progress update

Today, I just spent a little bit of time organizing and arranging the future layout. Nothing too much or difficult. 
The only real issue that I have having is trying to find the best spots to place the components. I want to make sure that when designing the case soon that nothing will be out of place for when a case is 3D printed.

<img width="1119" height="608" alt="image" src="https://github.com/user-attachments/assets/3beb8db1-6d60-4099-b65a-5e57da9598ac" />

<img width="1544" height="860" alt="image" src="https://github.com/user-attachments/assets/6472e226-60aa-4d4d-9a60-5362c2262b27" />

Not yet finished with the design, but this is a good start. I'll do some work in the following days...

**Total time spent: 2h30m**

# December 10th: Routing progress

After school today, I have decided to spend some time just routing, so I could get the PCB design done and ready for Autodesk Fusion.

<img width="1918" height="1032" alt="image" src="https://github.com/user-attachments/assets/3663d9af-afc1-4898-ae12-dd88cc66dc10" />

**Total time spent: 1h**


