![XLAT logo](https://github.com/teamfinalmouse/xlat/blob/main/img/xlat_logo_black_33.png)

# Welcome to the Finalmouse XLAT wiki!

For an introduction to what XLAT is and how to use it, please see https://github.com/teamfinalmouse/xlat/blob/main/README.md

There's also this overview video:<br/>
[![XLAT overview video](http://img.youtube.com/vi/RyWXZj3j_xU/0.jpg)](http://www.youtube.com/watch?v=RyWXZj3j_xU "XLAT overview")


On this wiki, you'll find information on how to build the XLAT firmware, a list of curated latency measurement results of popular mice, how to connect different mice to XLAT and even how to build your own XLAT from scratch.

## Known limitations
The current XLAT firmware is not fully parsing USB HID descriptors and is expecting click data to be in a "standard" location inside the USB HID reports. This works for most mice, but not all. For example, some Vaxee mice might put the click data in a non-standard (not standard HID BOOT protocol). The same is true e.g. for the Glorious Model O 2 Wireless. 

We are currently working on implementing a full HID descriptor parser, but it's not ready yet. Once this works, a new XLAT version will be released and this should add support for many more mouse models.


![XLAT usage example](https://github.com/teamfinalmouse/xlat/blob/main/img/xlat_sample.png)