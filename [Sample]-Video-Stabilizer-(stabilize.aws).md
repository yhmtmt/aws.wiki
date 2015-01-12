# Video Stabilizer
This document introduces how the video stabilizer can be instantiated in aws. The sample script is `sample/stabilize.aws` and you need to prepare following environment.  

* Executable aws built on Windows with FWINDOW definition. 
* Executable remote commands built on the Unix like system (assuming Linux or Cygwin).  
* A correct `.aws` file at a directory executing `stabilize.aws` in the Unix like system.

This image stabilizer is the same as which used in the video [http://youtu.be/Mtr8ON90Afc](http://youtu.be/Mtr8ON90Afc). To run the sample, 

1. Run aws
2. Run script with an argument the path to the video file.
 
# Filter Graph Setup
![filter graph](http://www2.kaiyodai.ac.jp/~matumoto/stabilizer_wiki/fig_filter_graph.png)  

In the script, a filter graph is constructed as the figure above. To construct the graph, first the script instantiates channels which connect between filters. The five lines in the script below do the task.  

    channel imgr clr    #original color image
    channel imgr clr_d  #original color image 
    channel imgr gry    #original grayscale image
    channel imgr clrs   #stabilized color image
    channel imgr grys   #stabilized grayscale image
  
The filter graph contains five channels listed in the table below.
![channels](http://www2.kaiyodai.ac.jp/~matumoto/stabilizer_wiki/tbl_channels.png)
The left most column shows the instance name, and the center and right column show the name of channels registered in the factory and the corresponding C++ class name. Because this filter graph only processes images, all of the channels used here are the image channel which actually encapsulates OpenCV's Mat object. The channel is not only transferring data, but also provides schemes of the mutual exclusion and the data synchronization. There are two channel classes handling image; one is "imgr" and another is "imgc". "imgr" transfers its reference to the destination, and "imgc" transfers its clone. You need to be careful and use "imgc" if you transfer image data to multiple destination. Anyway, in this sample, we do not have any multi-funout channels, all the image channels are instantiated as "imgr".  

After instantiating channels, filters below are instantiated.  
![filters](http://www2.kaiyodai.ac.jp/~matumoto/stabilizer_wiki/tbl_filters.png)  
There are four filters; the instance names, the filter names registered in factory, and the corresponding C++ class names are listed in the table. 
### video  
The filter plays an video file specified as the parameter, and outputs a color image in a cycle. Because the aws need to be specify absolute time the filter graph is running, you need to specify the time epoch of the video file  specified. Related code in the script is below.  
    
    if filter vfile video -i -o clr; then
        fset video file $1 # configuring video file with the first argument of the script
        fset video abs_time "[Sun Jan 11 15:00:00.000 2015]" # configuring time epoch
    else
        echo "Failed to instantiate video"
        exit 1
    fi

### fgry  
The filter converts an input color image to a grayscale image, and outputs both the grayscale image and the original color image in a cycle.   

    if ! filter gry fgry -i clr -o gry clr_d; then
        echo "Failed to instantiate filter fgry"
        exit 1
    fi

### fstab  
The filter is the key of the filter graph that removes the image's translations and rotations. The filter takes the grayscale and color images and outputs their stabilized grayscale and color images. For motion calculation, only the grayscale image is used, the input color image is just for the transformation. Note that the input two images should be taken at the same time. In this example, "fgry" provides the input images with same time stamp. The script configures a ROI for tracking frame motion and the coefficient determining the amount of canceling motions in each parameter directions.

    if filter stab fstb -i gry clr_d -o grys clrs; then
    # setting ROI for the stabilizer
        fset fstb rx 448 ry 310 rw 1024 rh 64
    # setting pyramid level for the stabilizer
        fset fstb plv 2
    # alpha0: rotation angle control rate, alpha2: x translation cotnrol rate    
    # alpha5: y translation control rate, beta: total control rate (affect on all parameters)
        fset fstb alpha0 0.001 alpha2 0.9 alpha5 0.001 beta 0.00001 # setting control parameters
        fset fstb bdisp yes #display stabilizer infromation
    else
        echo "Failed to instantiate filter fstb"
        exit 1
    fi

### win  
The filter shows the image transferred from the input channel to the Window. Actually, "dswin" draws the images to the Direct3D surface. So you can modify the appearance by using rich 3D rendering APIs if you create new filter inheriting the filter and override the method. The script configures the window size, though the size is changed to fit the images in the input.

    if filter dswin win -i clrs -o; then 
        fset win Hwin 1920 Vwin 1080 Hfull 1920 Vfull 1080
    else 
        echo "Failed to instantiate filter win"
        exit 1
    fi
