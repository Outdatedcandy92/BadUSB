# Journal

---

# Inital Research and Planning (25/11/25)

## Preface
The goal for this project is to make a rubber ducky that straight up looks like a normal USB drive and even shows up as a mass storage drive.
The plan is to take an existing sandisk USB case and fit a custom PCB inside it making it look like an actual genuine USB drive.
I had a sandisk cruzer lying around, so I decided to take it apart and look inside. What I found was basically a NAND chip with everything (include the USB PCB connector) inside it. The entire USB drive was basically empty inside and there was just a 11x16mm ish chip. The goal is to basically create something small enough that it can fit inside the cruzer case.

## Research

For this project all I really need are 3 components-
1) EMMC (for the storage)
2) MCU (for interfacing with USB and EMMC)
3) LDO (for converting 5v into something safe for the chips)


The MCU is basically acting like a bridge between the emmc and host, and it will enumerate itself as a mass storage device while also acting like a HID device.
Finding small sized parts here was the most challenging part, I had to dive deep to find small MCU and EMMC chips (that were not too expensive), and here's what I ended up with-

### EMMC
most EMMC chips come in a 11.5x13mm bga package which is almost the same size as the chip I found in my sandisk cruzer, I had to do a bit of digging around and I ended up selecting `MKEMF016GT1E-C` which is a 16GB EMMC by MK, it was pretty cheap at ~$9/piece so it was alright for this project.

### MCU
This was a bit hard to decide as finding a small MCU with EMMC and USB interface was kinda hard, I had to  do a **LOT** of research and deep dives (chatgpt helped out a ton, and it also hallucinated a ton) but eventualy I ended up with STM32U575 which I ended up replacing with a cheap STM32 MCU `STM32F401CCU6` which is a 7x7 OFN so it was pretty much perfect for this.

### LDO
finding a small LDO was kinda tough but not as hard as the MCU, since I'm just stepping down 5V to 3.3V and the 5v is from the USB, efficiency and dropout voltage really didn't matter that much. And in the end I went with `MIC5524-3.3YMT-TZ` which is a fixed 500ma LDO in a 1x1mm package (tiny!!)


After selecting these I kinda just skimmed over their datasheets and just layed out the components in the PCB editor to get a feel for their size.

![image](https://hc-cdn.hel1.your-objectstorage.com/s/v3/61cd77ab8f2cc8c8400a8b2e09983ae4b187d23d_image.webp)

---

# It's so over (kinda)

I was pretty much locked in for the entirety of yesterday and started to work on my schematics and PCB. 
It's been a while since I've worked with a STM32 MCU, so figuring that part took an embarrassingly long time for me ☠️. The EMMC chip wiring was very straightforward as I only need to add decoupling capacitors for its power pins and that was it. 
After figuring out how to wire up the MCU I pretty much finished the schematics (only the SDIO interface was pending)

![Screenshot 2025-11-25 190955](https://hc-cdn.hel1.your-objectstorage.com/s/v3/a8cb81a2fc0e11fb51e281496224a69570b286b7_screenshot_2025-11-25_190955.webp)


After getting all the passives in I went over to the PCB editor to just see the componenet layout and how everything would come together.

![Screenshot 2025-11-25 190945](https://hc-cdn.hel1.your-objectstorage.com/s/v3/aead429a251fd3283f4b94a4ca7c42cb556f9a9c_screenshot_2025-11-25_190945.webp)

It's not hard to notice that making this on a single sided board is practically impossible while keeping the size small, So I've decided to place my MCU and EMMC on top layer and then most of the passives at the bottom. I'm currently using 0402s for my passives but I think they're too big and I will most likely switch over to 0201s later.


### It's Over!? (26/11/25)

After doing the PCB layout I came back to the schematic editor to wire up the EMMC data lines and then I realized something. The STM32 MCU (in the 48QFN package) does not have the pins for EMMC 💀. I pretty much skimmed over the datasheet at the start and did not bother to read the dedicated pinout section to see if my package actually had all the SDIO pins, which was a big mistake. But I don't think it should be that hard to fix, I will most likely have to move over to a bigger package size, maybe 10x10. This is a bit problematic as 10x10 is borderlining that max size I can have for my board while fitting it inside a sandisk cruzer shell.

---

# We are so back (28/11/25)

After a shit ton of more research I found a good alternative for the MCU. The new MCU is the `STM32F405RGT6` its a 10x10 LQFP package. It's a bit bigger but atleast it's got all the SDIO pins available, as a bonus it's also a whole lot cheaper, its only around ~$4/p.

And after finalizing the MCU I speed ran the schematics in under an hour
![image](/https://hc-cdn.hel1.your-objectstorage.com/s/v3/ebafecc2032676e2ebc1efbcbd558611550672d7_image.webp)

Moving on the PCB, this was a bit difficult because I wanted to keep the cost as low as possible so no via in pad or small vias. This was problematic because of the fine pitched BGA package of the flash. Luckily the flash has a lot of NC pins which after some searching I found were safe to route wires through. This was a life saver and helped me fanout the SDIO.
![image](https://hc-cdn.hel1.your-objectstorage.com/s/v3/f8cc681e0df9681cdf9b860ab6ee8c88d5d2ab1e_image.webp)
 
---

# Finished PCB

Changed the board dimensions a bit cause of the new big 10x10 MCU,I ended up with a 15mm wide boards which I have no idea if its going to fit inside the cruzer case or not.

Fanning out the SDIO pins was pretty awful and the SDIO pinout on my STM32 MCU also did not help, I ended up having to have the EMMC data traces on two layers. I went with a 4 layer board for solid reference planes for my data traces. The stackup was SIG/GND/PWR/SIG.

This was my chopped fanout for the emmc chip
![image](https://hc-cdn.hel1.your-objectstorage.com/s/v3/e9100d926794ac93c921d048af241962256b44c6_image.webp)
 ![image](https://hc-cdn.hel1.your-objectstorage.com/s/v3/cf242c72c3502b36941511da0ec42f9545292030_image.webp)


Here's what the final PCB looks like
![image](https://hc-cdn.hel1.your-objectstorage.com/s/v3/85a1d6eef47d065c0f2a063eda9a11aef31e0326_image.webp)

![image](https://hc-cdn.hel1.your-objectstorage.com/s/v3/53988c182ea8aad61c42bd6816007cdbce4e90fc_image.webp)


This is what my final PCB looked like (zones turned off)
![image](https://hc-cdn.hel1.your-objectstorage.com/s/v3/efaf85d246ed23c8aab2e07fca83a5b6f29c34b8_image.webp)

as you can see I clearly didn't bother with any length tuning for the EMMC lines as it's pretty pointless for this project as the MCU speed is just not that fast enough for any skews to happen.

I also ended up switched from 0402s to 0201s as previously mentioed. 0402s were just not going to fit in my board properly.
