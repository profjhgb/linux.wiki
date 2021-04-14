I am a university professor and, as I have chosen not to use any presentation software extensively, such as PowerPoint or Keynote, the use of my tablet is absolutely crucial in each of my many weekly classes.
I have a Wacom Intuos S and it works perfectly on Linux, with just a few tweaks, listed below:
* Install the following three packages: **xf86-input-wacom, libwacom** and i**nput-wacom**
* Obtain the pen identifier with the following command: **setwacom --list**
* If you are using two monitors, as I am currently using, it is important to fix the operation of the pen on only one of them: **xsetwacom set "Wacom Intuos S Pen stylus" MapToOutput eDP**

Attention: "Wacom Intuos S Pen stylus" and "eDP" are specific to my computer