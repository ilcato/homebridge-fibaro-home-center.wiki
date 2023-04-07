Version 1.2.18
+ Fixed issue #139

Version 1.2.17
+ Fixed issue #107

Version 1.2.16
+ Added support for Elero Roller shutter 
+ Cleanup code

Version 1.2.15
+ Added support for Nice Roller shutter

Version 1.2.14
+ Fixed double call #72 #108 #111

Version 1.2.10
 + Fix service type for Wall Socket binarySwitch #114
 + Support multilevel sensor
 + Support doorbell
 + Support valve
 + Increase max target temperature to 100

Version 1.2.8
+ Use admin user for setting global variables
+ Added partial support to Nice roller shutters

Version 1.2.7
+ Use ca.cer only for https urls
+ Support for garage door opener additonal states (opening, closing, stopped)
+ update dependencies
+ Fix issue #71

Version 1.2.4
+ Removed again Virtual Devices for Home Center 2 - Cannot fully test it

Version 1.2.3
+ Restore Virtual Devices for Home Center 2
+ Removed Logitech Harmony implementation. Please use the specific homebridge plugin
+ Fix some bugs

Version 1.2.2
+ Expose climate zones as thermostats (only heating zones for HC2)
+ Remove previous (not working) thermostat implementation

Version 1.2.1
+ Refactoring
+ Fix issue #48
+ Fix Global Variable dimmers blinks

Version 1.1.17
+ Fixed issue #20

+Version 1.1.16
+ Fixed homebridge UI parameter schema

Version 1.1.15
+ Fix ca.cer error when not using URL param

Version 1.1.14
+ Added global variable dimmers

Version 1.1.13
+ Fix Global variables get issue
+ Cleanup code

Version 1.1.12
+ Fix Global variables set issue

Version 1.1.11
+ Added support for com.fibaro.hvacSystem
+ Fix lock issue
+ Fix CO sensor issue 
+ Fix Global variables update issue

Version 1.1.10
+ Added momentary switch accessory for each scene starting with _. See the wiki page https://github.com/ilcato/homebridge-fibaro-hc3/wiki/Adding-scenes-as-momentary-switches

Version 1.1.9
+ Complete thermostat support

Version 1.1.8
+ Fix warning on Security System Target State
+ Fix Fibaro heat controller setting temperture

Version 1.1.7
+ Fix color management forr lights
+ Fibaro heat controller support

Version 1.1.6
+ Fix dimmer status

Version 1.1.5
+ Fix slowness warning

Version 1.1.4
+ Fix device update error 

Version 1.1.3
+ Reduce number of homebridge slowness warnings 

Version 1.1.2
+ Added support fo https for homebridge running in docker containers

Version 1.1.1
+ Fix ca.cer location finding for homebridge UX

Version 1.1.0
+ Support for https connection to Home Center 3
  + Put ca.cer file in the same folder as config.json and use url parameter to point to Home Center via https
+ Removed deprecated library

Version 1.0.12
+ Fix globalVariable error after homebridge 1.3

Version 1.0.11
+ Fix cachedAccessories error after homebridge 1.3

Version 1.0.10
+ Fix warning error after homebridge 1.3

Version 1.0.9
+ Fix lock state error

Version 1.0.7
+ Fix room name inn device name management

Version 1.0.6
+ Added new config parameter for adding room name to the device name

Version 1.0.5
+ Added support for com.fibaro.FGDW002

Version 1.0.4
+ Added support for new color controller: com.fibaro.FGRGBW442 and com.fibaro.FGRGBW442CC

Version 1.0.3
+ Fixed log management

Version 1.0.2
+ Fixed module dependencies

Version 1.0.1
+ Fixed configuration for Plugin Settings GUI

Version 1.0.0
+ Production release
+ Support Plugin Settings GUI

Version 0.0.9
+ Yet another fix to venetian blind device issue

Version 0.0.8
+ Fix to venetian blind device issue

Version 0.0.7
+ Fixed compatibility with homebridge 1.*

Version 0.0.6
+ Fixed temperature sensor read

Version 0.0.5
+ Immediate action execution, no default delay

Version 0.0.4
+ Removed thermostats devices: waiting for API documentation

Version 0.0.3
+ Fix security system
+ Fix Brightness control

Version 0.0.2
+ Added support for thermostat
+ Added support for enablecoolingstatemanagemnt
+ Added support for global variable based switches
+ Added support for Harmony devices
+ Added support for Security system

Version 0.0.1
+ Initial version.
+ Support only for basic devices

