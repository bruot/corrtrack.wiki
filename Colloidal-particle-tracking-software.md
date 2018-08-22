# CorrTrack Project Home

**CorrTrack is a scientific tool to perform particle tracking on movies.** It has an intuitive interface with clickable area on the image to select the initial tracking parameters. It is fast and can analyze movies of several gigabytes in a few seconds.

The algorithm uses a correlation kernel to find the center of the particles and implements subpixel resolution by fitting the correlation map between the images and the kernel to a 2d-parabola near the maximum correlation. It is well suited to track colloids in dilute regimes.

![CorrTrack window](https://www.bruot.org/hp/corrtrack/pics/corrtrack_window_300px.png)

CorrTrack supports the following movie formats:

* .raw/.rawm format from [xiFastMovie](https://github.com/bruot/xifastmovie/wiki), a tool to record fast movies with Ximea cameras
  
* .xiseq format from [Ximea](https://www.ximea.com/)
  
* .cine format (version 1) from [Phantom](https://www.phantomhighspeed.com/)
  
* .pds format from [Pixelink](http://pixelink.com/)
  
* Folders of image files (image sequences) through the `folder2xiseq.py` script that converts such folders to .xiseq movies
  
* Still image files in most common formats
  
## Getting CorrTrack

CorrTrack works on Windows 7, 10 and Debian Jessie (at least). It is expected to be compatible with most other operating systems, including Mac.

Binaries are only provided for Windows. For other systems, you should compile the [sources](https://github.com/bruot/corrtrack).

**Latest release: [CorrTrack 2.11 for Windows x64 download](https://www.bruot.org/hp/corrtrack/releases/2.11/corrtrack_2_11_win_x64.zip) (35 MB) ([sig](https://www.bruot.org/hp/corrtrack/releases/2.11/corrtrack_2_11_win_x64.zip.asc))**

Older releases:
  * [CorrTrack 2.10 for Windows x64 download](https://www.bruot.org/hp/corrtrack/releases/2.10/corrtrack_2_10_win_x64.zip) (35 MB) ([sig](https://www.bruot.org/hp/corrtrack/releases/2.10/corrtrack_2_10_win_x64.zip.asc))
  * [CorrTrack 2.9 for Windows x64 download](https://www.bruot.org/hp/corrtrack/releases/2.9/corrtrack_2_9_win_x64.zip) (8.2 MB) ([sig](https://www.bruot.org/hp/corrtrack/releases/2.9/corrtrack_2_9_win_x64.zip.asc))
  * [CorrTrack 2.8 for Windows x64 download](https://www.bruot.org/hp/corrtrack/releases/2.8/corrtrack_2_8_win_x64.zip) (8.4 MB) ([sig](https://www.bruot.org/hp/corrtrack/releases/2.8/corrtrack_2_8_win_x64.zip.asc))

## Resources

Go to [Tutorial](https://github.com/bruot/corrtrack/wiki/Tutorial) to learn how to use CorrTrack.

## Licence

CorrTrack is released under the terms of the [GNU General Public Licence v3](https://www.gnu.org/licenses/gpl-3.0.txt).

Feedback on and contributions to this project are welcome!
