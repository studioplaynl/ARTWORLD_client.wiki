to create the best looking, smallest png files with transparency:

[5. Using the Trimage GUI Tool](https://www.digitalocean.com/community/tutorials/reduce-file-size-of-images-linux#5-using-the-trimage-gui-tool)
The trimage GUI Tool is a basic drag and drop software. The added files are automatically compressed to the possible lossless file size.

The installation is similar to the previous methods.

sudo apt install trimage
After the installation is complete, we can access it by searching “trimage” on the system. The trimage window looks like the following image:

Reduce Image Size Trimage
Reducing image size using ‘trimage’
The supported columns are:

Name of the file
Size of the original image
Size of the converted image
Percentage of compression
The tool overwrites the original image. The compression is minimal due to the fact that the compression is lossless.

Quite good compression on the first run, but takes quite some time before it is finished.

Average reduction in size: 16%

After that reduce color with pngquant:
pngquant 64 --force  --skip-if-larger  *.png

Average reduction in size: 68.25%

