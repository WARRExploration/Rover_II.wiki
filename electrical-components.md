##### Here, all electrical components will be documented over time as we progress.

### Energy Storage
We will use two Batteries with different nominal Voltages.
The first one is a 12s 44V 5000mAh LiPo that will deliver current to all motors and other parts eventually harmful to people around the Rover. This Battery will be equipped with an emergency switch (Is discussed in the appropriate section below). A Key feature of this battery is the possibility to charge it as two 6s LiPo‘s! This makes charging way easier.

https://www.stefansliposhop.de/Akkus/SLS-XTRON/SLS-XTRON-STICKPACK/SLS-XTRON-5000mAh-12S1P-44-4V-30C-60C-SP::1389.html (30.10.2018)

The second LiPo has 6s 22V 3000mAh. It will be used for our processing unit and therefor feature no emergency capability as this could potentially harm Software and Hardware.

### Microcontroller
Several Micro-controllers are needed in all our PCB's. Each driver for the BLDC motors will feature it's own Micro controller as well as the PCB that will charge our LiPo's. The Microcontroller we decided to use is the STM32F40X_LQFP64.

https://www.st.com/resource/en/datasheet/dm00037051.pdf (29.10.2018)

### Emergency switch
We will use the same emergency switch (S100/80) as last year (ERC 2018). It is made to disconnect a dc current with a nominal voltage of 48V safely. 
It was sponsored by **Schaltbau GmbH** (https://www.schaltbau-gmbh.com). We are very happy with the build quality and reliability! It is recommended to use an emergency switch of this kind, as AC switches don't reliably disconnect DC power sources!  

Here the link to the switch itself: https://www.schaltbau-gmbh.com/en/Products/Contactors/Single-and-double-pole-emergency-switches/S100-80-Series/