# OpenGOO level file format

Format of file: xml

Extension of file: .ogl

**Base tags:**

* level
* limit
* startarea
* goo
* target
* joint
* background
* thorn
* ground

**Experimental tags:**

* resource

##Tag level
_Description of tag_

**Base properties:**

* width – width of level
* height – height of level

**Experimental properties:**

* name – name of level
* description – description of level
* screenshot – screenshot of level
* music – music of level
* gravity – gravity of level
* time - limit of time ( 0 - no limit of time)
* rotation

##Tag startarea
_Startarea object uses to define the game start position_

**Base properties:**

* width – width of startarea
* height – height of startatrea
* id - is a number to identify different startarea (0 is first startarea)
* type – type of the goos that start from this startarea (STD, RMV, BLN, STK)
* number - is the number of the goos that start from this startarea

**Experimental properties:**

##Tag limit
_Description of tag_

**Base properties:**

**Experimental properties:**

##Tag goo
_Description of tag_

**Base properties:**

**Experimental properties:**
* appearance

##Tag target
_Description of tag_

**Base properties:**

**Experimental properties:**

##Tag joint
_Description of tag_

**Base properties:**

**Experimental properties:**

##Tag background
_Description of tag_

**Base properties:**

**Experimental properties:**

##Tag thorn
_Description of tag_

**Base properties:**

**Experimental properties:**

##Tag ground
_Description of tag_

**Base properties:**

**Experimental properties:**

***

##Tag resource
Description of tag

**Base properties:**

* id - id of resource
* link - for example link on .png or .ogg file
