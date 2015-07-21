## Welcome to the echelon-html wiki!

The purpose of this tool is to display an specified image within a MIL-STD-2525C friendly or assumed-friendly unit frame with 
 specified size indicator (echelon).
 
 The default will show a crystal blue frame, however the image parameter is used to specify an image to be contained within the frame.
 If the "sidc" parameter is used without an image specified, the tool will look for the country code in the specified Symbol ID Code and
 attempt to obtain a corresponding flag image to display within the frame, otherwise the crystal blue is used.  If it is desirous that
 the image appear 100% of the time, then the user should specify the url in all cases.
 
 The image rendered may be controlled (affected) by providing overriding Identity, MIL-STD-2525 symbol set (B - reduced 80% or C), the 
 output size, image, and unit size (mobility ignored).

Below are some samples:

[http://n.n.n.n/echelon-html?sidc=sfgp-------c---&2525b&size=200](http://n.n.n.n/echelon-html?sidc=sfgp-------c---&2525b&size=200)
![](https://raw.githubusercontent.com/bugraker/echelon-html/master/resources/assets/misc/samples/sfgp_2525b.png)

***

[http://n.n.n.n/echelon-html?sidc=sfgp-------aus-&size=300](http://n.n.n.n/echelon-html?sidc=sfgp-------aus-&size=300)
![](https://raw.githubusercontent.com/bugraker/echelon-html/master/resources/assets/misc/samples/friendly_2525c.png)

***

[http://n.n.n.n/echelon-html?sidc=sagp-------fpa-&size=300](http://n.n.n.n/echelon-html?sidc=sagp-------fpa-&size=300)
![](https://raw.githubusercontent.com/bugraker/echelon-html/master/resources/assets/misc/samples/assumed_friend_2525c.png)

***

[http://n.n.n.n/echelon-html?sidc=ssgp--------kp-&size=300&ech=N%f20KOREA&note=MUSUDAN%20LAUNCH&20SITE](http://n.n.n.n/echelon-html?sidc=ssgp--------kp-&size=300&ech=N%f20KOREA&note=MUSUDAN%20LAUNCH&20SITE)
![](https://raw.githubusercontent.com/bugraker/echelon-html/master/resources/assets/misc/samples/suspect_2525c.png)

***

[http://n.n.n.n/echelon-html?sidc=sggp-----------&size=300&ech=SUS POV&notex=Suspicious vehicle spotted in local shopping mall.No oher information is available.](http://n.n.n.n/echelon-html?sidc=sggp-----------&size=300&ech=SUS POV&notex=Suspicious vehicle spotted in local shopping mall.No oher information is available.)
![](https://raw.githubusercontent.com/bugraker/echelon-html/master/resources/assets/misc/samples/exercise_van_2525b.png)

