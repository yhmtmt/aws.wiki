# Video Stabilizer
This document introduces how the video stabilizer can be instantiated in aws. The sample script is `sample/stabilize.aws` and you need to prepare following environment.  

* Executable aws built on Windows with FWINDOW definition. 
* Executable remote commands built on the Unix like system (assuming Linux or Cygwin).  
* A correct `.aws` file at a directory executing `stabilize.aws` in the Unix like system.

This image stabilizer is the same as which used in the video [http://youtu.be/Mtr8ON90Afc](http://youtu.be/Mtr8ON90Afc). 

# Filter Graph Setup

