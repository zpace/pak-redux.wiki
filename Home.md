Welcome to the pak-redux wiki!

This project will aggregate codes and procedure descriptions for IFU (especially SparsePak, HexPak, and GradPak) data reduction. The contributors are motivated by a desire to modernize (and hopefully improve) reduction procedures.

# Getting Started
In a perfect world, taking spectroscopic data should be motivated by a specific science goal. Hopefully, as you are proposing, you have thought of how your experimental configuration (e.g., grating choice, camera-collimator angle, and even the specific IFU used) best probes the physical processes of interest to you.

You really should mock up your setup before you propose. Back in the day, Steve Crawford wrote a [tool](https://github.com/zpace/pak-redux/tree/master/crawford_bench_sim) that handled SparsePak simulation, in part to justify the [Bench upgrade](https://github.com/zpace/pak-redux/tree/master/bench_upgrade) that took place in the late aughts. The tool does *not* reflect the current Bench setup, so any observation planning for which it is used should be taken as a very rough approximation. A current task is to rewrite the simulator, preferably in a more modern language, ideally with most original functionality (such as ray-tracing) in place.

# How to observe
Marsha Wolf and Eric Hooper are working on a document that will detail what sort of calibration data should be taken. While this does not guarantee success, you have a better chance at optimal reduction if you take:

* dark frames (several every night, maybe even a set both before and after each night)
  * the Bench Spectrograph is quite stable, so you probably will not see much change over the course of a night
* bias frames (one set for your run is probably enough?)
* dome flats (several every night)
* sky flats (taken at twilight every night when conditions permit: since the Bench has poor blue throughput, the sky flats help calibrate the blue end better)
  * face the telescope towards the dark side of the sky
  * use short exposures (~30 sec is probably a good bet) as twilight begins, and inspect them as they finish reading out. If it peaks at about 40k or 50k counts, you're probably good. Keep taking them and upping the exposure time, as twilight fades. You will be up to a minute or so by the end.
* arc lamps (a set per night wouldn't hurt)
  * the continuum on the WIYN arc lamps is pretty formidable, so you may have to adjust the exposure time to get the best lines that you can. There may be a general rule for this