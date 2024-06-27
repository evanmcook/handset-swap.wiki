### soldering the XLR-4 connector 

`**!BEFORE YOU BEGIN SOLDERING PUT THE BOOT OF THE CONNECTOR ON THE CABLE!**  `  
`**!BEFORE YOU BEGIN SOLDERING PUT THE BOOT OF THE CONNECTOR ON THE CABLE!**  `  
`**!BEFORE YOU BEGIN SOLDERING PUT THE BOOT OF THE CONNECTOR ON THE CABLE!**  `  
`YOU WILL BE UPSET IF YOU DON'T PUT THE BOOT ON FIRST!`

the pinout i choose to use is:



### `XLR-4 Wiring Table`

| Wire Color  | XLR-4 Pin | Circuit Purpose
| ------------- | ------------- | ------------- |
| green | 1| transmitter/mic + |
| red | 2|  transmitter/mic - |
| white| 3| receiver/ear + |
| yellow| 4 | receiver/ear - |  

you might also encounter 

| Wire Color  | XLR-4 Pin | Circuit Purpose
| ------------- | ------------- | ------------- |
| clear | 1| transmitter/mic + |
| pink | 2|  transmitter/mic - |
| white| 3| receiver/ear + |
| translucent yellow| 4 | receiver/ear - |  

***

`HAVE YOU CHECKED TO ENSURE YOU HAVE THE BOOT ON THE CABLE BEFORE YOU SOLDER?`

ensure the leads are exactly the length of the solder cup, so your solder joints are neat and there is no chance of shorting between pins.  
it helps if you use an XLR-4 M to hold the connector steady while you solder. it is best to find the Neutrik assembly guide for your chosen XLR connector.  
 [for example, the NC4FX connector guide suggests 18mm exposed cable and 4mm stripped copper.](https://www.covid.com/catalog/documents/NC3MX-BAG-assembly.pdf)

### mounting the replacement PCB to the chassis  

before soldering any wiring to the replacement PCB, mount the replacement PCB to the chassis using the screws saved from the disassembly step. slowly tighten the screws, checking that the plastic push button cover inside the chassis still has free range of motion. it is possible that the screws will not be tightened to be flush to the PCB. this is fine. the priority is to ensure that the push button can both engage and debounce to disengage. take time to ensure that the push button cover has travel, then proceed.

### soldering wires to the replacement PCB

there is screenprinting on the bottom edge of the replacement PCB that reads "p2 p1 p4 p3". this is the pinout for the XLR-4 connector on the other side of the cable. if your pinout is color coded identical to the `XLR-4 Wiring Table` above, you will solder **red, green, yellow, white** from left to right.  
  
*please note that the XLR-4 pins are not in numerical order on the PCB*, and this soldering order `DIFFERS` from the XLR-4 Wiring Table above.  

### `PCB Wiring Table`

| label on board |wire color   | order to solder to board |
| ------------- | ------------- | ------------- | 
| p2 | red  | 1 |  
| p1 | green | 2 |  
| p4 | yellow | 3 |  
| p3 | white | 4 |  
<img src="https://github.com/evanmcook/handset-swap/blob/main/images/05_wiring/05_PCB_wiring.JPG" alt="the mouthpiece is off-center here" width="20%" height="20%">  


you might also encounter

| label on board |wire color   | order to solder to board |
| ------------- | ------------- | ------------- | 
| p2 | pink  | 1 |  
| p1 | clear | 2 |  
| p4 | translucent yellow | 3 |  
| p3 |  white | 4 |  





do not trim the internal wires that come from the coiled cable in to the chassis of the phone. doing so disables the builder from reconnecting to the replacement PCB.

### positioning the mouthpiece and wire management

because the phone is being modified to serve an alternate purpose from its original design, some compromises will need to be made. for example, the replacement transmitter element in the mouthpiece is significantly larger than the transmitter in the original assembly. because the wiring for the XLR-4 connector routes through the same space that the transmitter element occupies, the transmitter element may be off-center in the chassis. this is perfectly acceptable– however!  

please pay attention to the height of the new transmitter element. sealing the transmitter portion of the chassis with the modified mouthpiece grille when the new transmitter element is not seated adequately deep in the chassis can cause the mouthpiece grille to shatter, or the chassis to snap. if either happens, the mechanical fastening of the mouthpiece grille will be rendered unusable. this breakage is not easily repairable.

the wiring between the new transmitter element and the XLR-4 connector route through the same half-circle channel to reach the PCB. it's best to start with too much 22 AWG hookup wire between the transmitter element and the PCB, do a test fit of the pushbutton module, mark how much hookup wire you need, trim to length, and then solder. it is best to avoid opening and closing the chassis once the wiring is complete.  use the zip tie saved from the disassembly step to provide strain relief to all 6 wires at the transmitter end of the PCB.  


<img src="https://github.com/evanmcook/handset-swap/blob/main/images/05_wiring/05_wiring.JPG" alt="the mouthpiece is off-center here" width="20%" height="20%">


[move to final installation step](https://github.com/evanmcook/handset-swap/wiki/06:-final-installation)