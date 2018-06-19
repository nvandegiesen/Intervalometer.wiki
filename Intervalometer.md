_**Welcome to the Intervalometer Wiki!**_

**Intervalometer**  
The idea is very simple. According to [Uijlenhoet & Stricker](https://doi.org/10.1016/S0022-1694(99)00032-3), rainfall that is more or less stable can be parameterized through one parameter, _Λ_. This implies that by measuring the intervals between drops hitting a surface, one should be able to estimate _Λ_ and, thereby, most that is of interest regarding rainfall, including its radar cross section or backscatter. One could also simply measure the arrival rate of drops but the intervals add a bit robustness as it is supposed to follow a Poisson distribution. By simply keeping track of the first, say, four moments of the interval distribution, one can estimate the associated Poisson distribution and derive variables such as the rainfall rate and drop-size distribution.

Work so far has mainly focused on the sensor, electronics, and the theory. 

_Sensor_  
The sensor consists of two parts:  
1. A piezoelectric element, in this case a 36 mm Kepo FT-35T-2.9AL-888, available, for example, for Euro 0.76 at [Conrad](https://goo.gl/0TH6fy{:target="_blank"}).
2. A 3D-printed holder, for which the original SCAD code can be found here: [SCAD Code Intervalometer](https://github.com/nvandegiesen/Intervalometer/blob/master/Piezo_Holder.scad). The resulting STL file, that can be fed directly to most 3D printers, can be found here: [STL File Intervalometer](https://github.com/nvandegiesen/Intervalometer/blob/master/Piezo_Holder.stl). When you click on this link, the design should be rendered within GitHub.  
The piezoelectric element is glued into the holder, and this is coated to make it all waterproof. A short video on how to construct the sensor can be found here: https://youtu.be/DjLQ7p746hg. This should be the result:
![sensor|Width 100](https://github.com/nvandegiesen/Intervalometer/blob/master/Sensor.jpg)



_Electronics_  
A first prototype of the electronics was built in July 2017. Basically, the circuit first amplified the signal from the piezo and then fed the signal through a diode to a capacitor, forming a simple peak-detect-and-hold system. The voltage on the capacitor was then read out through an analogue pin of an Arduino UNO. This circuit was greatly simplified through the work of Jan Jaap Pape, who found that during field trials in Myanmar, even this simple circuit picked up too much noise, as described in his reports for Utrecht University:

* [Report](https://github.com/nvandegiesen/Intervalometer/blob/master/JanJaapPape_Report%20Drop%20Counter.pdf)
* [Logbook](https://github.com/nvandegiesen/Intervalometer/blob/master/JanJaapPape_Logbook.pdf)

Instead, Jan Jaap used a very simple "knock detector" circuit as shown below. As soon as the Arduino measures a voltage above a certain threshold, it registers the time and then shortens the piezo, making the circuit ready quickly (<5ms) for the next drop. Instead of using a hardware filter, a software bandpass filter was used. This produced satisfying results. The scheme looks like:

![Drop counter scheme](https://github.com/nvandegiesen/Intervalometer/blob/master/BasicCircuit.png)

Since the first trials in Myanmar, the electronics were developed further to be used for citizen science, especially in the [FloodCitiSense project](https://www.researchgate.net/project/FloodCitiSense-Early-warning-service-for-urban-pluvial-floods-for-and-by-citizens-and-city-authorities). Instead of an Arduino UNO, an [Adafruit Feather](https://www.adafruit.com/product/2772) is used together with a [Real-Time-Clock / SD Card shield](https://www.adafruit.com/product/2922), which uses much less energy (10mA @ 3.3 V). 

The Bill of Materials can be found here: [DropCounter BoM](https://docs.google.com/spreadsheets/d/1sfvHQftK0ESCj8k2m9oS3tdpTiwoOWckVbygFhTLQp4/edit?usp=sharing).  

The electronics were implemented on the prototyping part of an [Adafruit Arduino Data Logging Shield](https://www.adafruit.com/product/1141). This allows for simply writing the measured intervals between drops to a SD-card and also provides access to a real-time clock. Next step is to design PCB that fits directly in the shield.

_Code_  
The Arduino code is relatively simple and can be found here at the GitHub depository: [DropCounter.ino](https://github.com/nvandegiesen/Intervalometer/blob/master/DropCounter.ino)
The Arduino code used so far does not yet include storage on the SD card.

_Theory_    
Most of the theory has been presented at the 2017 EGU General assembly.
The abstract can be found here: http://meetingorganizer.copernicus.org/EGU2017/EGU2017-3196.pdf
The poster includes most of the early reasoning and some theoretical results: [EGU Poster](https://github.com/nvandegiesen/Intervalometer/blob/master/Intervalometer.pdf). There is a Jupyter notebook as well that can be found here.?????

