Many aircraft broadcast their position and altitude using ADS-B technology. With an inexpensive receiver and free software, a Raspberry Pi can receive and decode these signals.

## Required Parts

The only required addition to the Raspberry Pi noise monitor hardware is an inexpensive USB radio:  
NooElec NESDR Mini 2 SDR $22  
http://www.amazon.com/dp/B00P2UOU72/ref=sr_ph?ie=UTF8&qid=1448413545&sr=1&keywords=nooelec+nesdr+mini+2

## Optional Parts for better reception

The NooElec radio includes an inexpensive antenna. For better results, an antenna tuned to the ADS-B frequency of 1090 MHz is recommended. FlightAware sells a suitable antenna:  
1090MHz ADS-B Antenna - 66cm / 26in $45  
http://www.amazon.com/1090MHz-ADS-B-Antenna-66cm-26in/dp/B00WZL6WPO/ref=sr_1_1?s=electronics&ie=UTF8&qid=1448413718&sr=1-1&keywords=FlightAware

I also use the FlightAware filter. It is recommended for urban areas where there may be a lot of radio interference:  
ADS-B 1090MHz Band-pass SMA Filter $20  
http://www.amazon.com/ADS-B-1090MHz-Band-pass-SMA-Filter/dp/B010GBQXK8/ref=sr_1_2?s=electronics&ie=UTF8&qid=1448413718&sr=1-2&keywords=FlightAware

You will need two cables, a long one from the antenna to the filter and a short pigtail from the filter to the USB dongle. Be careful buying the antenna cable, there are inexpensive cables available with an SMA-RP male connector. This is not what you want! The correct cable is SMA-Male to N-Male. The length of the antenna cable depends on your requirements. I bought a 20' cable from L-Com:  
CA-SMNMT020 SMA-Male to N-Male 240 Series Assembly 20.0 ft $30  
http://www.l-com.com/coaxial-sma-male-to-n-male-240-series-assembly-200-ft

The pigtail is  
RF coaxial coax cable assembly SMA female to MCX male right angle 6" $5  
http://www.amazon.com/coaxial-cable-assembly-female-right/dp/B00CP17WMG/ref=pd_bxgy_23_3?ie=UTF8&refRID=1CF9Z3CTSHACNDCNGQA0



