---
layout: post
title: "bare metal on a blue pill, following an stm32f0 course"
date: 2026-12-03
tags: [stm32, embedded, bare-metal]
---

i wanted to learn bare-metal stm32, and the youtube course i'm following uses an f0 chip. the board i actually got is a blue pill (stm32f103c8t6, cortex-m3). so this post is my map for doing the f0 course on an f1: where every pin goes, which docs to read, and what changes in the code.

## the board is not the chip

the blue pill is a stm32f103c8t6 in an lqfp48 package plus a few parts around it:

- an 8 mhz crystal (on pd0/pd1) and a 32.768 khz crystal (on pc14/pc15)
- a 3.3 v regulator, a micro-usb connector, a reset button
- a led on pc13 and a power led
- two boot jumpers (boot0, boot1) and a 4-pin swd header

the chip has 48 pins and the board brings out most of them to two 20-pin headers. pa13/pa14 go to the swd header, pd0/pd1 only go to the crystal, and pb2/boot0 only go to the jumpers.

## the pins, in 3d

this is the tinkercad blue pill model. every label sits next to its pin. click a header pin to draw its connection to the chip lead and see what it can do. click the crystals, the micro-usb connector, the leds or the reset and boot parts to see how they are wired, and use the 3V3, GND and 5V buttons to light up each power net.

{% include bluepill-3d.html %}

two things to know about it: the lead positions on the chip are worked out from the chip marking, and clones can differ, so treat the chip pin numbers as "per the datasheet" and the routing lines as logical connections, not copper traces.

## reading the datasheet without drowning

three documents matter, in this order:

1. **datasheet (ds5319, stm32f103x8/xb).** the pin definitions table first: it gives every pin's alternate functions, its i/o level (ft means 5 v tolerant) and its default function after reset. then the electrical characteristics when you wire something real.
2. **reference manual (rm0008).** this is where registers live. read the memory map, then rcc (clocks), gpio and afio, then the peripheral you are using (usart, timers, adc, i2c, spi).
3. **programming manual (pm0056).** only for the cortex-m3 core: nvic, systick, exceptions.

use the search box under the 3d model for step one: type `pa9` or `usart1` and it shows the functions on that pin. then open the datasheet at the same row.

## the f0 course on an f1: what changes

the course will not run unchanged. the core is different (m0 vs m3), but what actually breaks your code is the peripherals:

- **clock gating.** gpio is on `AHBENR` on f0 and on `APB2ENR` on f1 (`IOPCEN`, not `GPIOCEN`).
- **gpio mode.** f0 uses `MODER` (2 bits per pin). f1 uses `CRL`/`CRH` (4 bits per pin: mode and cnf together), and there is no `AFR`: the alternate function is fixed per pin, and remaps go through `AFIO->MAPR`.
- **usart.** f0 has `ISR`, `TDR`, `RDR`. f1 has `SR` and `DR`.
- **exti.** f0 uses `SYSCFG->EXTICR`, f1 uses `AFIO->EXTICR`, and the interrupt names differ.
- **adc and i2c.** these are different peripherals, not renamed registers. plan to rewrite them from the manual.

the blink on the blue pill led (pc13, on when the pin is low):

```c
#include "stm32f1xx.h"

static void delay(volatile uint32_t n) { while (n--); }

int main(void) {
    RCC->APB2ENR |= RCC_APB2ENR_IOPCEN;                      // clock for gpio c
    GPIOC->CRH = (GPIOC->CRH & ~(0xFu << 20)) | (0x2u << 20); // pc13: output push-pull, 2 mhz
    for (;;) {
        GPIOC->BSRR = 1u << (13 + 16);  // low: led on
        delay(500000);
        GPIOC->BSRR = 1u << 13;         // high: led off
        delay(500000);
    }
}
```

pc13 is in `CRH` because pins 8 to 15 live there, and it is the 6th nibble (13 - 8 = 5, so shift 20).

## a converter for the register code

paste the register-level code from the course, pick the chip you are coming from and the chip you are going to, and it rewrites what it can and flags what it can't. it knows f0, f1 and f4. it is a set of pattern rules, not a compiler: always read the notes under the output, the "check by hand" ones are the places that need real thought.

{% include stm32-convert.html %}

the table under it is the same information as a cheat sheet.

## getting code onto the board

you need one of two things: an st-link v2 (a cheap usb dongle) on the swd header, or a usb-serial adapter on pa9/pa10 with boot0 set to 1 so the built-in bootloader accepts the firmware. build with `arm-none-eabi-gcc` and the cmsis headers.
