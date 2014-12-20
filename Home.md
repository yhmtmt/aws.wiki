# AWS 

## Usage

## Installation
### Windows  
The build environment should be Visual Studio 2010 or later. After downloading aws's codes, creating the console application project including the aws's codes and libraries below.
* [OpenCV](http://opencv.org/)
* [Windows SDK](http://msdn.microsoft.com/ja-jp/windows/desktop/aa904949.aspx)
* [DirectX SDK](http://www.microsoft.com/en-us/download/details.aspx?id=6812)
* [POSIX Thread (pthread) for Windows](http://sourceforge.net/projects/pthreads4w/)
* [libjpeg](http://sourceforge.net/projects/libjpeg/)
* [libcurl](http://curl.haxx.se/libcurl/)
* [cminpack](http://devernay.free.fr/hacks/cminpack/index.html)  

The include and library paths of the libraries should be correctly set at the project. Be careful of how the binaries of the libraries are built. If you need to construct x64 build environment, you need to prepare the binaries of them compiled as x64 ones. Also you should note that the Visual Studio version used for the compilation of the libraries. If you use the binaries built on different version of Visual Studio, you should prepare their corresponding runtime libraries for both Debug and Release.  
To use aws effectively, you should construct UNIX like system on your Windows system by installing cygwin.  
* [Cygwin](https://www.cygwin.com/)  

If you need to play video through DirectShow install both Haali Media Splitter and ffdshow
* [Haali Media Splitter](http://haali.su/mkv/)
* [ffdshow](http://sourceforge.net/projects/ffdshow-tryout/files/)  

### Linux  
### Petalinux (cope with Xilinx tools)  
## Samples
