This page was started to collect information about using Rhino and Grasshopper plug-ins in Compute. The majority of these plug-ins weren't developed to run in a headless Rhino and some may need a little work to get going.

Please feel free to add to it!

## Karamba3d

In order to load the Grasshopper plug-in, either
* (a) the Rhino (licensing) plug-in needs to be manually loaded ([#128](https://github.com/mcneel/compute.rhino3d/issues/128)), or
* (b) a "karamba.ghlink" file can be added to the Libraries folder that contains `C:\Program Files\Rhino 7 WIP\Plug-Ins\Karamba`

I haven't yet figured out a way to load the license, typically loaded using the `Karamba3DGetLicense` command, but it will work in either Free or Trial mode.