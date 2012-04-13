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
![All the basics elements](http://dl.dropbox.com/u/3122897/example.jpg)

* OpenGOO use tag and name for recognize the objects of the level to change this properties open the "object properties" whit [SHIFT + CTRL + O] 

![Object properties example](http://dl.dropbox.com/u/3122897/screenshot-2012-04-13T20%3A08%3A44.jpg)

* All the elements have different properties:
    
    + Display is automatic
    + Limit : Id=limit tag=#limit
    + Start area : id=TYPEOFGOO-ID-NUMBEROFGOOS tag=#startarea  (i.e. RMV-0-15)

         `the TYPEOFGOO could be: DYN (dynamic, when is linked is unremovible) or RMV (when is linked is removible)`

         `the ID is a number to identify different startarea`

         `NUMBEROFGOOS is the number of the goos that start from this area`
    + Target : id=target:GOAL tag=#target

         `GOAL is the numbar of the goo collected for win` 

    + Ground : id=WhatYouWant tag=#ground
    + GOO : id=TYPEOFGOO-ID tag=#goo
         
         `TYPEOFGOO could be: DYN (dynamic, when is linked is unremovible) or RMV (when is linked is removible)` 
 
         `ID is a number to identify different GOO`

     + Joint : id=J-ID tag=#joint title=GOOID1-GOOID2
         
         `ID is just the id of the joint`
         
         `GOOID1 and GOOID2 are the id of the two GOO linked with this joint`
    
         example
         ![Example of a Joint definition](http://dl.dropbox.com/u/3122897/screenshot-2012-04-13T21%3A04%3A58.jpg)
   

![A complete level!](http://db.tt/Qfcte6oe)



