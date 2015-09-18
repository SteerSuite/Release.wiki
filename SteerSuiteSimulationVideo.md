


Note: it is best to look over [[SteerSim]] first to understand the command format.

 [[SteerSim]] has the ability to dump ppm files for each of the frames renderd from the simulation. This can be done with the following command.



../build/bin/steersim -ai hybridAI -config configs/pprAI-config.xml -testcase ../testcases/4-way-oncomming.xml -saveFramesTo ./frames/



the config option is optional but highly recomended. Especially because one of the options in the config file controls the size of the images taken of the simulation.



&lt;!-- Width of the openGL window in pixels --&gt;<br />&lt;windowSizeX&gt;1200&lt;/windowSizeX&gt;

&lt;!-- Height of the openGL window in pixels --&gt;<br />&lt;windowSizeY&gt;800&lt;/windowSizeY&gt;



Which means changing the size of the window after the simulation has started could have undesired affects.

Then __during the simulation to start dumping frame press the "home" key on your computer and to stop either the simulation could be ended or the "end" key could be pressed.__

TO convert the files to a movie it is recommended to use ffmpeg/avconv like so



#!/bin/bash<br /><br />baseDirectory=$1<br />fileBasename="frame"<br />frameSize=$2<br /><br />#example Usage<br /># ./encodeVideo &lt;dir&gt; &lt;width_x_height&gt;<br /># ./encodeVideo ./frames/ 1200x800<br /><br />path=$baseDirectory$fileBasename<br /><br />echo $dir<br /><br />ffmpeg -y -i $path%d.ppm -acodec libfaac -ar 44100 -ab 96k -coder ac -me_range 16 -subq 5 -sc_threshold 40 -vcodec libx264 -s $frameSize -b 1600k -cmp +chroma -partitions +parti4x4+partp8x8+partb8x8 -i_qfactor 0.71 -keyint_min 25 -b_strategy 1 -g 250 "scenario_".mp4



This will save the video as "scenario_.mp4"

-- [[Main.GlenBerseth]] - 2013-12-20
