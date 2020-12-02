# What is the UTCI?
UTCI (Universal Thermal Comfort Index) is an index that express temperature of what the weather "feels like". It takes into account the air temperature, mean radiant temperature, relative humidity, and wind speed in a human energy balance model to give a temperature value that is indicative of the heat stress or cold stress felt by a human body in the outdoors (ref. Ladybug Tools). <br>
Try it: [UTCI Calculator](https://antonellodinunzio.online/web-project/utci-tool/utci-calculator.html)

# Calculate UTCI using Biomet
1. Open Envimet Headquarter and Click on Biomet ![1](https://github.com/AntonelloDN/Morpho/blob/master/wiki/UTCI/01.PNG) 
2. Select the "atmosphere" output folder and select the hours to calculate (available hours are highlighed in light blue). Use <kbd>SHIFT+LEFT CLICK</kbd> to select more than one hour
![2](https://github.com/AntonelloDN/Morpho/blob/master/wiki/UTCI/02.PNG) 
3. Select UTCI tab and add the criteria for calculation: e.g. calculate only at 1.4 meter.
![3](https://github.com/AntonelloDN/Morpho/blob/master/wiki/UTCI/03.PNG)
4. Run the calculation. A new folder will be created with binary files inside (EDT/EDX):
![4](https://github.com/AntonelloDN/Morpho/blob/master/wiki/UTCI/04.PNG)

## Play with this example to see how read those output: [07 EXAMPLE](https://github.com/AntonelloDN/Morpho/tree/master/examples/grasshopper/07_morpho_utci)