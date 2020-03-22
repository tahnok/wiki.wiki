kobo touch: https://en.wikipedia.org/wiki/Kobo_Touch

version: 2.4.0

serial number: KG3182600024B

display: 800 × 600

links to follow:

 - https://www.mobileread.com/forums/showthread.php?t=217160
 - https://wiki.mobileread.com/wiki/Kobo_Touch_Hacking (out of date, but good start)
 - https://bitbucket.org/david_weese/kobo-weather-app/src/master
 - https://sites.google.com/site/gibekm/hardware/kobo/kobo-as-tablet


Installed kfmon: https://www.mobileread.com/forums/showthread.php?t=314220 which is some kind of launcher, adds Plato and Koreader

FBInk may be useful, a utility for showing images and text on the kobo, included with kfmon: https://github.com/NiLuJe/FBInk, with python bindings: https://github.com/NiLuJe/py-fbink/blob/master/hello.py

Tried installing: https://www.mobileread.com/forums/showthread.php?t=254214 but seems to have not started things?


## Reset

    Press and hold the Home button. 

    While holding the Home button, slide the power button to the right several times to turn on your eReader.
    Continue holding the Home button and wait until the power light blinks rapidly.
    Let go of the Home button. 
    You'll see a Restoring message on the screen

## Developer mode?

```
[DeveloperSettings]
EnableDebugServices=true
```

## Wifi

Seems like the wifi antenna is at the top of the PCB. Some kind of chip by inpaq (site is down) but some datasheets show the general pinout: http://mt-system.ru/sites/default/files/docs/acm4-5036-a1-cc-s.pdf