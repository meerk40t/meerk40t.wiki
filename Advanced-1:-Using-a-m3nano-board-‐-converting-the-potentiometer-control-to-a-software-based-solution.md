A lot of the K40 lasers do come with a hardware panel to control the laser power: either with a knob type potentiometer or with a digital control panel

![K40-control-panels](https://github.com/user-attachments/assets/6f9299fa-2640-493f-8d11-4bcbd84f6bd4)

If your laser is equipped with a m3nano board (recognizable by its purple colour):

![grafik](https://github.com/user-attachments/assets/ae31f08c-ae3d-48f6-81f8-dbba1e0da2f3)

then you can convert the hardware potentiometer control to a software based control, i.e. you have full control over the laser power level within MeerK40t!

**Note:** After these modification steps the potentiometer control will no longer work!

### Hardware changes

To change to the m3nano based power control you need to follow these steps:

1. Prepare a 4 wire JST connector (JST XH 4 pin) that will go to the laser power control on the top right of the board: 

   ![grafik](https://github.com/user-attachments/assets/0cfbba0b-fcf7-4bb9-a93a-d56684b645fb)

   (For reference: the pins are from left to right: V+ PWM TL GND)

2. These 4 wires need to go the Power Supply Unit (PSU), where they will replace the wires coming from the hardware potentiometer control

   Usually your laser is equipped with one of two PSU types:

   ![psutype](https://github.com/user-attachments/assets/8371aabb-4b94-4acf-a1f8-1692a3a51055)

3. Depending on the PSU type you need to ...

   * PSU 1 (green terminal with screws)

      ![pinout](https://github.com/user-attachments/assets/31aadbd2-b6aa-401f-b339-4f54345d438f)

      * remove the existing wires connected to ``5V`` and ``IN`` on the power supply that run to the potentiometer on your laser engraver (#5 and #6)
      * insert (replace) the ``PWM``-wire from your m3nano board to now empty IN terminal (#5)
      * insert (replace) the ``V+``-wire from your m3nano board to now empty 5V terminal (#6)
      * add the ``GND``-wire from your m3nano board to the existing wire in the GND terminal (#4)
      * add the ``TL``-wire from your m3nano board to the existing wire in the L terminal (#3)

   * PSU 2 (two DuPont connectors)

      ![grafik](https://github.com/user-attachments/assets/e6dbbcc6-0145-4fc8-a726-9381450f2516)
    
      * remove the two existing JST connectors (JST XH 2 pin connected to K- K+ and JST XH 3 pin connected to G IN 5V)
      * prepare two new connectors: a two pin connector with just one wire coming from the ``TL`` wire on your board (ending up at the right side) and 3 pin connector with the remaining 3 wires from the board ``G`` ``PWM`` ``V+`` (from left to right)
      * insert these two new connectors in the now empty slots on the PSU

### WARNING

***A WORD OF CAUTION: YOU CAN EASILY DAMAGE YOUR CO2 TUBE IF YOU ARE SETTING A TOO HIGH MAXIMUM POWER LEVEL***

To ensure that you don't burn out your tube with too much power (and the author of this paragraph burnt out his first tube within 1 hour because he didn't know better):

1. Know the maximum mA that your tube supports. A typical 35W/40W tube will likely have a maximum current of between 12mA and 15mA.
2. Fit a mA meter.
3. Use the slider here to set a maximum power than delivers the maximum current for your tube when constantly firing.

### Meerk40t Power Control
You can now control the power via the m3nano controller with MeerK40t (starting from 0.98b1) or with K40whisperer (starting from 0.69)

MeerK40t now knows two power settings:

1. A global maximum power setting (think of this as the 1:1 equivalent of your former potentiometer): 

   ![459572272-4f3749e6-33bf-4675-bb7f-4c99e70cdb0f](https://github.com/user-attachments/assets/91c67383-4ad4-41aa-8c67-9646ed870956)

2. A power setting per operation, usually given as ppi in a range between 0 and 1000. This setting will be treated as a fractional power in thousandths of your maximum power (explained above), so 1000 = full max power, 500 = 50% of your max power, 50 = 5% of your max power