Welcome to the Wild and Wonderful world of Bioinformatics. Having control of your data, and knowing how to manipulate and mine it, is the only way you can get to what you really want to know. Learning how to access your data, filter it, and combine it with other data will allow you to bring your subject area expertise to bear, and will open up insights into your system.

## Operating Systems

### Windows
Though disparaged by most professional Bioinformaticians, you can still do a lot with Windows. Most commercial GUIs run on Windows. Web based applications are generally system agnostic, though many run better in Chrome or Firefox.

A Downside to Windows is that it greatly restricts the programs you can run. Almost all Bioinformatics tools are designed on and for the Linux command line. Plus there are numerous command line tools that allow you multiple ways to access your data. 

On Windows 10, you can actually install Linux as an application. Directions for doing so can be found [here](https://www.howtogeek.com/249966/how-to-install-and-use-the-linux-bash-shell-on-windows-10/).

A hugely important tool in Bioinformatics is R. You should install [R](https://www.r-project.org/) and [R Studio](https://www.rstudio.com/).

You can also use Windows to connect to the HPC, or some other Linux server. There are multiple applications for this, a recommended one is [MobaXterm](https://mobaxterm.mobatek.net/).

### Mac OS

Apple's operating system is built on top of Linux, so the command line is as easy as opening a terminal. However, the terminal doesn't support X11 forwarding. This means if you use the terminal to connect to a Linux server like the HPC, you wont be able to see any graphics. To get around this, install [XQuartz](https://www.xquartz.org/) and use that as your terminal. Its a little harder to visually customize XQuartz, but a guide is here...

A hugely important tool in Bioinformatics is R. You should install [R](https://www.r-project.org/) and [R Studio](https://www.rstudio.com/).


### Linux

Awesome, you're pretty much good to go. 

A hugely important tool in Bioinformatics is R. You should install [R](https://www.r-project.org/) and [R Studio](https://www.rstudio.com/).

## Text Editor

You're going to need a text editor, for programming, editing metadata files, and occasionally looking at data files. Please note, WORD IS NOT A TEXT EDITOR. Word processors will add a lot of other things to the file besides the plain text. These extra things will choke any other program that tries to read the file. On Windows, also avoid notepad. You can do much better.

"What's the best text editor?" can bring out some strong opinions. The Emacs vs vi religious wars are legendary. Built into most Linux system are Emacs and vi (or vim), and nano. Nano is the simplest, but does the least. The others can do much more, but are confusing for beginners. It is good to know at least a few vi basics, as it will be on any Linux system you encounter. However, unless you really want to go old school hard core, I would suggest a more modern editor. [Sublime](https://www.sublimetext.com/) and [Atom](https://atom.io) are widely used, amazingly powerful, and available on all platforms. Other favorites include [Notepad++](https://notepad-plus-plus.org/) (Windows) and [BBEdit](https://www.barebones.com/products/bbedit/) (Mac).  
