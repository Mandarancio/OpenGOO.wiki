This is a simple guide to create new level for OpenGOO, now the level are **simple svg files** with some tag inside it.
The easier way to create a level is using [**Inkscape**](http://www.inkscape.org/).
 
### What you need
* Last OpenGOO version ([guide](https://github.com/Mandarancio/OpenGOO/wiki/How-to-start))
* Inkscape
    + Ubuntu `sudo apt-get install inkscape` 
    + Fedora `yum install inkscape` 
    + Archlinux `pacman -S inkscape` 

### How start:
* Start Inkscape
* Set the dimension of the page, it rapresent the display, so I use a standard 1280x1024 (OpenGOO scale at the right dimension) ![Page settings]
(http://dl.dropbox.com/u/3122897/screenshot-2012-04-13T19%3A59%3A11.jpg)

* Now you can add all the elements of the level (the color of this elements is not necesary):
    + The limit of the level (rectangle tool [F4])
    + Some goos start areas (rectangle tool [F4])
    + Ground (line tool [shift + F6])
    + Goo (circle tool [F5])
    + Joint (line tool [shift + F6])

* You can also add some background shape with different level (the color of this object will be the color displaied) (line tool [shift + F6])

An example of all the elements:
![All the basics elements](http://db.tt/gVCCJ2HJ)

* OpenGOO use tag and name for recognize the objects of the level to change this properties open the "object properties" whit [SHIFT + CTRL + O] 

![Object properties example](http://dl.dropbox.com/u/3122897/screenshot-2012-04-13T20%3A08%3A44.jpg)

![A complete level!](http://db.tt/Qfcte6oe)

