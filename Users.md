# Who's using PNGJ

Some people and projects using this library - experiences and comments from users. Contributions are welcome.

----

**[JogAmp.org](http://jogamp.org/)**, set of high performance Java libraries for 3D Graphics, Multimedia and Processing:

  "... we use PNGJ for PNG texture     loading, which is AWT independent and pretty much more efficient."

Ref: http://forum.jogamp.org/png-s-flipped-vertically-tp4025452p4025457.html 

----

**[QR Code plugin for Grails ](http://grails.org/plugin/qrcode)** includes PNGJ.

Some comments from the author, in this [interview](http://groovy.dzone.com/news/dzone-interviews-shawn)

----

[GeoServer.org](http://geoserver.org/), an open source Java server to share and edit geospatial data, is using PNGJ 
for [faster PNG encoding](http://geo-solutions.blogspot.com.ar/2013/10/pure-java-png.html).


-----

An example of Writing Indexed PNG Using **[PNGJ + Clojure](http://www.acooke.org/cute/ExampleofW0.html)**

----

PNGJ is reported to have been used successfully in **Android**: [ref1](http://stackoverflow.com/questions/11874616/grayscaled-bitmaps-in-android),  [ref2](http://stackoverflow.com/q/12226201/277304).

----
From Dillan Cooke, Android Developer (TouchPOW!) :

  I was looking for a method to write PNG files on Android 
  with good   compression and very controllable memory usage.  
  We have been using it for a couple months now in our Android app [Just Add Text](https://play.google.com/store/apps/details?id=com.touchpow.justaddtext), and it is perfect!  Much thanks!
  
----

It has been used to implement experimental-academic alternatives to standard PNG prediction, [using Neural Networks](http://prineblog.wordpress.com/2011/06/21/neural-network-as-predictor-for-image-coding-png/) ([ref](http://stackoverflow.com/questions/5656960/png-encoder-add-own-filter-implementation))

----

Last but not least: I created this library for my own needs, it's part of a (private) software I developed for creating high quality **[stereograms](http://hjg.com.ar/st/index-en.html)**.

----