---
title: Custom Black Magic Probe
description: The Black Magic Probe is a pretty interesting open source ARM debugger project, so I decided to modify the existing design and make one myself.
image: /img/2021/bmp_1.webp
tags: [projects]
---

Continuing on the train of learning about ARM debuggers, I decided to take a look at one that I heard about for a long time and supported all the chips that I was interested in experimenting with next. However, the $60 price tag was a bit out of my budget. Since it's an open source project, I took a look at the [schematics](https://github.com/blacksphere/blackmagic/wiki/Debugger-Hardware) and upon realizing it used an STM32F103 which I had some of, I decided to make one myself.

### Design

In order to keep the design compact and manufacturable with the limited components I had on hand, I changed a couple of things on the schematic. The USB TVS diodes and voltage translators were removed. The original design used a pair of P-channel MOSFETs to control target power, but I switched it out for an LDO instead. I connected the UART pins to a TRRS connector and added a Tag-Connect footprint for programming.

![](/img/2021/bmp_schem.webp)

The PCB layout was relatively straightforward, but I had to use a 6.3 mil trace/space to keep everything small.

![](/img/2021/bmp_layout.webp)

### Manufacture

Manufacturing the PCB was the difficult part. To avoid drilling holes and cutting out the PCB manually, I brought out my CNC router to help me out. Since the PCB was now the exact correct size, I couldn't tape on risers to etch both sides at once, so I did one at a time. Having one side face down also caused differences in etching rates so this improved overall quality. This was all back in April which was before I built my PCB agitator, so I'm surprised the traces actually came out mostly fine. Even the solder mask was decent considering I hadn't developed my vastly improved technique yet.

![](/img/2021/bmp_5.webp)
![](/img/2021/bmp_6.webp)
![](/img/2021/bmp_9.webp)
![](/img/2021/bmp_10.webp)
![](/img/2021/bmp_11.webp)
![](/img/2021/bmp_12.webp)

### Flashing

Flashing the BMP firmware onto the STM32 was tricky since I accidentally destroyed the programming pads while soldering. I had to solder some thin wires onto the LQFP package, but it worked out in the end.

![](/img/2021/bmp_7.webp)
![](/img/2021/bmp_8.webp)

As always, I 3D-printed a case to protect the fragile PCB. I tried out JTAG for the first time and even programmed an ATSAMD21 breakout I made.

![](/img/2021/bmp_3.webp)
![](/img/2021/bmp_4.webp)
![](/img/2021/bmp_6.webp)
![](/img/2021/bmp_1.webp)
![](/img/2021/bmp_2.webp)
