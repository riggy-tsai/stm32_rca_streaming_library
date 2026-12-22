# RCA_streaming_library / PAL Video streaming

This can be used in float for transmitting float signal/ plotting graph to the shore side. 


Video 

https://github.com/user-attachments/assets/0384a118-03ef-42aa-aeda-c14c96c2ab07


<!-- <video width = "320" height="240" controls> -->
<!-- <video src='demo.mov' type="video/mp4" controls></video> -->
<!-- </video> -->

It is in my stm32 project and merge in with a lot of irrevlent functions.  

## Hardware configuration

* DMA channel, 
* SPI(MOSI) pin
* Timer pin
* A 7-24V battery pack. 

Updated from later. I have finished the tasks (Sort of). My setup here: 

TIM2->Channel 2: 
* Prescaler Value 16

SPI1:
* Data Size 8 bits
* Prescaler value 16
* Baud rate 4.5Mb/s
* Clock Polarity Low 
* Clock Phase 1 Edge

SPI1_TX in DMA1_Channel_3:
* Polarity is set to LOW (Cuz the image itself can have a higher delay) Change the Video Trigger_Offset if the video quality is very bad and overlapping 

Wiring Diagram: 

TiM3_CH2 ──[ 560 Ω ]────┬──────► Video In

SPI1_MOSI - [260 ohms] -──┘             (Connect it together)

GND ────────────────────────────────► GND (Video/Audio GND)


If you have any problem. Please feel free to drop an issue to me or like send me a email. I will my best to answer it within a few days 

Output is impressive. If you have spare time, you can also add another DMA buffer for audio effect. That should cost one more pins and 1 more resistor or something like that 

I have tested this on STM#2f103 and it works there. The effect is going to be more impressive if we have used stmf4 series board but ask your hardware 

