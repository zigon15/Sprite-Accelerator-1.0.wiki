# Welcome to the Sprite Accelerator 1.0 wiki!

## Parts Used
* [Mimas V2 Spartan 6 FPGA Development Board](https://numato.com/product/mimas-v2-spartan-6-fpga-development-board-with-ddr-sdram)
* [Teensy 3.5 MCU Development Board](https://www.pjrc.com/store/teensy35.html)
* Several Male to Female Jumper Wires

## Code Overview
The [Verilog](https://github.com/zigon15/Sprite-Accelerator-1.0/tree/master/Verilog) folder contains all the verilog code need for the Sprite Accelerator. The [Arduino](https://github.com/zigon15/Sprite-Accelerator-1.0/tree/master/Arduino) folder contains the required Arduino libraries and an [example](https://github.com/zigon15/Sprite-Accelerator-1.0/tree/master/Arduino/GameEngineTest) Arduino sketch. The example sketch can be ignored as it used a lot of prerequisites but can still be used to see how some of the functions are used.

## C++ Code
In general the [Sprite Accelerator Library](https://github.com/zigon15/Sprite-Accelerator-1.0/tree/master/Arduino/libraries/SpriteAccelerator) contains code for creating low level objects whereas the [Game Engine Library](https://github.com/zigon15/Sprite-Accelerator-1.0/tree/master/Arduino/libraries/GameEngine) provides a layer of abstraction for some objects.

## Verilog Code
The [Base Folder](https://github.com/zigon15/Sprite-Accelerator-1.0/tree/master/Verilog) contains the SPI Slave driver as well as various other files that link all the files together. Sprite memory manipulation is done in the [Sprite Accelerator Folder](https://github.com/zigon15/Sprite-Accelerator-1.0/tree/master/Verilog/SpriteAccelerator). The [Vga Folder](https://github.com/zigon15/Sprite-Accelerator-1.0/tree/master/Verilog/Vga) contains the code that drives the VGA output from one of the two frame buffers

## Questions
If you have any questions feel free to contact me. 

***

I didn't really intend to release this code and it was my first attempt at making a Sprite Accelerator so the code isn't very good. I am working on [Sprite Accelerator 2.0](https://github.com/zigon15/Sprite-Accelerator-2.0) at the moment which will be better documented and have more useful features.
