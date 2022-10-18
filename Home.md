Welcome to the Hands-On-RTOS-FreeRTOS-with-Microcontroler-by-Brian-Amos-A-working-copy- wiki!

First off: I am a noob.
With both FreeRTOS and with Github, please be kind.

When working through the book: Hands-On RTOS with Microcontrollers by Brian Amos (published by Packt) I ran into several issues. 
I've made (WIP) a copy of the project on this page with corrections and tips as I go along.
The OS I'm working on is Windows 11 Pro.
The STM32STM32CubeIDE v1.5.1.

I unpacked the zip file from the publisher on: https://github.com/PacktPublishing/Hands-On-RTOS-with-Microcontrollers.
The book tells you to unzip to: c:\projects\packBookRTOS
But the screenshot shows you: c:\projects\pack**t**BookRTOS which is what I used. (Right-click and refresh the project.)

Also, the name inside the Chapter5_6\.project file read Chapters5_6.
So I also renamed project Chapters5_6 to Chapter5_6 since that was shown in the screenshot. (Right-click and refresh the project.)

When trying to Attaching Ozone 3.28 to the MCU in chapter 6, problems occured again.
I've found a website https://jimyuill.com/embedded-systems/study-guide-freertos-book/ that does also is follwoing the book and reporting corrections (and it looks nicer thatn this).
Jim also found errors in the Chapters5_6.jdebug file Chapter 6 "Attaching Ozone to the MCU"and has a new file made for it. He changed a number of things that he explains on his page.
This file assumes that you're using the original Chapters5_6 project name. I've changed it to Chapter5_6 since I already changed it and did not want to reload the whole project again. 
I also changed the line in Jimm's version 
  //JY, added:
  Project.AddSvdFile ("C:/Program Files/SEGGER/Ozone/Config/CPU/Cortex-M7.svd");
to:
  //JY, added:
  //Project.AddSvdFile ("C:/Program Files/SEGGER/Ozone/Config/CPU/Cortex-M7.svd");
  //RAMB, added:
  Project.AddSvdFile ("C:/Program Files/SEGGER/Ozone/Config/CPU/Cortex-M7F.svd");
since my MCU does have a FPU
'My' version can be downloaded.
I could not get the local Data for the tasks to show as described in the book on page 135. 
I downloaded Ozone v3.26, that worked for me.

When opening the freeRTOS_Nucleo767ZI.ioc in project Chapter5_6 I got the error:
    Invalid Input: Must be project's active .ioc file.
    Project's 'Chapter5_6' active one is 'Chapter5_6.ioc' file
I made a copy of the freeRTOS_Nucleo767ZI.ioc and renamed it: Chapter5_6.ioc

There is a small exclamation mark on the Chapter5_6 project, but that is due to some potential USART1 pin conflict (look at Pinout & Configuration --> Connectivity click on f.i. CAN1 and hoover over USART1)
![001- project overview](https://user-images.githubusercontent.com/9851541/196185895-2c38f010-3933-4080-9160-9cf29364fc51.jpg)

You can download a new packtBookRTOS-YYY-MM-DD.zip file with the correction as I work through the book.

From the book, page 119
I've tried to compile the first project from the book (Chapter5_6 with the (now latest) version 1.10.1 of STM32CubeIDE but got two warnings:
<SNIP>
C:/projects/packtBookRTOS/Drivers/STM32F7xx_HAL_Driver/Src/stm32f7xx_ll_usb.c:958:7: warning: 'packed' attribute ignored for type 'uint32_t *' {aka 'long unsigned int *'} [-Wattributes]
  958 |       USBx_DFIFO((uint32_t)ch_ep_num) = *((__packed uint32_t *)pSrc);
      |       ^~~~~~~~~~
<SNIP>
This is when I switched to STM32CubeIDE v1.5.1. and imported the project again, compiled and no more warnings.
So, unless I find out (or told) how to solve this, I'll stick with version 1.5.1

