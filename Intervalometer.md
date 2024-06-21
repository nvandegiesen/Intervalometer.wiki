_**Welcome to the Intervalometer Wiki!**_

**Intervalometer**  
The idea is very simple. According to [Uijlenhoet & Stricker](https://doi.org/10.1016/S0022-1694(99)00032-3), rainfall that is more or less stable can be parameterized through one parameter, _Λ_. This implies that by measuring the intervals between drops hitting a surface, one should be able to estimate _Λ_ and, thereby, most that is of interest regarding rainfall, including its radar cross section or backscatter. One could also simply measure the arrival rate of drops but the intervals add a bit robustness as it is supposed to follow a Poisson distribution. By simply keeping track of the first, say, four moments of the interval distribution, one can estimate the associated Poisson distribution and derive variables such as the rainfall rate and drop-size distribution.

Work so far has mainly focused on the sensor, electronics, and the theory. 

_Sensor_  
The sensor consists of two parts:  
1. A piezoelectric element, in this case a 36 mm Kepo FT-35T-2.9AL-888, available, for example, for under a few Euros at [Conrad](https://www.conrad.com/en/p/kepo-ft-21-5t-5-0as-467-piezoceramic-element-voltage-30-v-1-pc-s-710968.html).
2. A 3D-printed holder, for which the original SCAD code can be found here: [SCAD Code Intervalometer](https://github.com/nvandegiesen/Intervalometer/blob/master/Piezo_Holder.scad). The resulting STL file, that can be fed directly to most 3D printers, can be found here: [STL File Intervalometer](https://github.com/nvandegiesen/Intervalometer/blob/master/Piezo_Holder.stl). When you click on this link, the design should be rendered within GitHub.  
The piezoelectric element is glued into the holder, and this is coated to make it all waterproof. A short video on how to construct the sensor can be found here: https://youtu.be/DjLQ7p746hg. This should be the result:
![sensor|Width 10](https://github.com/nvandegiesen/Intervalometer/blob/master/Sensor1.jpg)



_Electronics_  
A first prototype of the electronics was built in July 2017. Basically, the circuit first amplified the signal from the piezo and then fed the signal through a diode to a capacitor, forming a simple peak-detect-and-hold system. The voltage on the capacitor was then read out through an analogue pin of an Arduino UNO. This circuit was greatly simplified through the work of Jan Jaap Pape, who found that during field trials in Myanmar, even this simple circuit picked up too much noise, as described in his reports for Utrecht University:

* [Report](https://github.com/nvandegiesen/Intervalometer/blob/master/JanJaapPape_Report%20Drop%20Counter.pdf)
* [Logbook](https://github.com/nvandegiesen/Intervalometer/blob/master/JanJaapPape_Logbook.pdf)

Instead, Jan Jaap used a very simple "knock detector" circuit as shown below. As soon as the Arduino measures a voltage above a certain threshold, it registers the time and then shortens the piezo, making the circuit ready quickly (<5ms) for the next drop. Instead of using a hardware filter, a software bandpass filter was used. This produced satisfying results. The scheme looks like:

![Drop counter scheme](https://github.com/nvandegiesen/Intervalometer/blob/master/BasicCircuit.png)

Since the first trials in Myanmar, the electronics were developed further to be used for citizen science, especially in the [FloodCitiSense project](https://www.researchgate.net/project/FloodCitiSense-Early-warning-service-for-urban-pluvial-floods-for-and-by-citizens-and-city-authorities). Instead of an Arduino UNO, an [Adafruit Feather](https://www.adafruit.com/product/2772) is used together with a [Real-Time-Clock / SD Card shield](https://www.adafruit.com/product/2922), which uses much less energy (10mA @ 3.3 V). 

An [Adafruit solar charger](https://www.adafruit.com/product/390) together with a [Pololu 3.3V buck/boost](https://www.pololu.com/product/2122) is used with a standard solar pannel and LiPo battery to power the electronics. 
Everything is housed on and in an enclosure, for which we chose the [Schneider Electric NSYTBS24198](https://www.schneider-electric.com/en/product/NSYTBS24198/abs-box-ip66-ik07-ral7035-int.h225w175d80-ext.h241w194d194-opaque-cover-h20/). 

For the citizen science project FloodCitiSense, the loggers were prepared by Disdrometrics now [BluChain](https://www.facebook.com/BluChainer/). The final construction is shown in [this video](https://youtu.be/1QWzAvLCGek). The final results are shown below. There is also an [instructional video](https://www.youtube.com/watch?v=TmK-tLE0BqY&index=1&list=UU8KkStJCo41s-Rr0TuMYtMw) on how to remove the SD card.

![Inside](https://github.com/nvandegiesen/Intervalometer/blob/master/P6190007.JPG)
![Outside](https://github.com/nvandegiesen/Intervalometer/blob/master/P6190005.JPG)

The buck/boost was soldered directly onto the output of the solar charger. This buck/boost circuit may not be necessary but the Adafruit solar charger put the solar panel output directly on its output pins. This seems to imply that this may go as high as 6V or a bit more in intense sun light, which may damage the Feather. With the buck/boost circuit, we can be certain that the output will always be 3.3V. The solar panel was connected to the solar charger, which in turn was connected to the LiPo battery (4000mAh). The buck/boost circuit power the Feather through a two pin JST connector. 

The electronics of the drop counter (three resistors, a transistor, and a terminal to attach sensor, see above) can be implemented on the proto-space of the Feather. To facilitate building a larger number of loggers, a simple PCB was designed that could accommodate the resistors and transistor. The sensor must be attached to a screw terminal.

The Bill of Materials can be found here: [DropCounter BoM](https://docs.google.com/spreadsheets/d/1sfvHQftK0ESCj8k2m9oS3tdpTiwoOWckVbygFhTLQp4/edit?usp=sharing).  

_Code_  
The Adafruit Feather is compatible with Arduinos. The code can be found here at the GitHub depository in two versions. The first version can be used during testing and sends results through the serial connection to the computer. The second code is for standalone use once everything seems to be working fine:
* [Intervalometer1.ino](https://github.com/nvandegiesen/Intervalometer/blob/master/Intervalometer1.ino): For testing with serial communication 
* [Intervalometer2.ino](https://github.com/nvandegiesen/Intervalometer/blob/master/Intervalometer2.ino): For stand alone, without serial communication


_Theory_    
Most of the theory has been presented at the 2017 EGU General assembly.
The abstract can be found here: http://meetingorganizer.copernicus.org/EGU2017/EGU2017-3196.pdf
The poster includes most of the early reasoning and some theoretical results: [EGU Poster](https://github.com/nvandegiesen/Intervalometer/blob/master/Intervalometer.pdf). 

There is an interactive [Jupyter notebook](https://mybinder.org/v2/gh/nvandegiesen/Intervalometer/master?filepath=AnalysisDropcounter.ipynb), which is still under development, which explains how the measurements can be related to rainfall rates. It will also contain a simple way to automatically translate the files from the SD-card containing the interval data into rainfall rates. You can either download the notebook and run it in your own preferred environment or register with Microsoft Azure to run it online.
