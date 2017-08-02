_**Welcome to the Intervalometer Wiki!**_

**Intervalometer**  
The idea is very simple. According to [Uijlenhoet & Stricker](https://doi.org/10.1016/S0022-1694(99)00032-3), rainfall that is more or less stable can be parameterized through one parameter, _Λ_. This implies that by measuring the intervals between drops hitting a surface, one should be able to estimate _Λ_ and, thereby, most that is of interest regarding rainfall, including its radar cross section or backscatter. One could also simply measure the arrival rate of drops but the intervals add a bit robustness as it is supposed to follow a Poisson distribution. By simply keeping track of the first, say, four moments of the interval distribution, one can estimate the associated Poisson distribution and derive variables such as the rainfall rate and drop-size distribution.

Work so far has mainly focused on the sensor and the theory. 

_Sensor_  
The sensor consists of three parts:  
1. A piezoelectric element, in this case a 36 mm Kepo FT-35T-2.9AL-888, available for Euro 0.76 at Conrad (https://goo.gl/0TH6fy).
2. A 3D-printed holder, for which the original SCAD code can be found here: [SCAD Code Intervalometer](https://github.com/nvandegiesen/Intervalometer/blob/master/Piezo_Holder.scad). The resulting STL file, that can be fed directly to most 3D printers, can be found here: [STL File Intervalometer](https://github.com/nvandegiesen/Intervalometer/blob/master/Piezo_Holder.stl). When you click on this link, the design should be rendered within GitHub.
3. A cork ring that acoustically isolates the sensor from the surface on which it is to be installed. I used 6.35 mm (1/4") thick cork sheet that is used for flooring, and cut it with a laser cutter. For the laser cutter, I used the free [RD Laserworks V8.01.18](http://en.rd-acs.com/down.aspx?TypeId=50074&FId=t14:50074:14) software. The design is very simple and can be found here: [Cork Ring](https://github.com/nvandegiesen/Intervalometer/blob/master/cork_cycle.rld).  
The piezoelectric element is glued into the holder, and this is spray painted to make it all water proof. This is then glued onto the cork ring, which, in turn, is glued on wherever one wants to place the sensor.
![sensor|Width 100](https://github.com/nvandegiesen/Intervalometer/blob/master/sensor.jpg)

_Theory_    
Most of the theory has been presented at the 2017 EGU General assembly.
The abstract can be found here: http://meetingorganizer.copernicus.org/EGU2017/EGU2017-3196.pdf
The poster includes most of the reasoning and some theoretical results: [EGU Poster](https://github.com/nvandegiesen/Intervalometer/blob/master/Intervalometer.pdf).

_Electronics_  
A first prototype of the electronics was built in July 2017. Basically, the circuit first amplifies the signal from the piezo and then feeds the signal through a diode to a capacitor, forming a simple peak-detect-and-hold system. The voltage on the capacitor is then read out through an analogue pin of an Arduino UNO. As soon as the Arduino measures a voltage above a certain threshold, it activates two mosfet transistors that then shorten the piezo and the capacitor, making the circuit ready quickly (<5ms) for the next drop. The scheme looks like:
![Drop counter scheme](https://github.com/nvandegiesen/Intervalometer/blob/641ba8e09177d66f08611aa5205c36b5c9d79b8d/DropCounter-JUL17.png)

The Bill of Materials can be found here: [DropCounter BoM](https://docs.google.com/spreadsheets/d/1sfvHQftK0ESCj8k2m9oS3tdpTiwoOWckVbygFhTLQp4/edit?usp=sharing).  

The electronics were implemented on the prototyping part of an [Adafruit Arduino Data Logging Shield](https://www.adafruit.com/product/1141). This allows for simply writing the measured intervals between drops to a SD-card and also provides access to a real-time clock. Next step is to design PCB that fits directly in the shield.

_Code_  
The Arduino code is relatively simple and can be found here at the GitHub depository: [DropCounter.ino](https://github.com/nvandegiesen/Intervalometer/blob/master/DropCounter.ino)
The Arduino code used so far does not yet include storage on the SD card.

