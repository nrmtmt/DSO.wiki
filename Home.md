# Welcome to the DSO project wiki!
## Introduction:
This library is intended to work with variety of JyeTech scopes. It has simple interface and can be easily added to other projects. More information below.
## Supported models:
* DSO068 - fully supported
* DSO112A - partially supported (scope has bugs in serial interface)
* Other scope types should work in DSO068 mode but this is untested.
## How to initialize:
First you need to create SerialPortAdapter object.  SerialPortAdapter implements IStreamResource interface.<br>
**C#**<br />
``` C#
SerialPortAdapter Adapter = new SerialPortAdapter(SerialPort serialPort)
```
Where `SerialPort` is `System.IO.Ports.SerialPort` port of JyeScope device.
After creating port you can create scope object. All scopes that are supported inherites abstract JyeScope class. You can manually initialize scope as shown below:<br>
**C#**<br />
``` C#
JyeScope DSO.DSO068.DSO068 scope = new DSO.DSO068(SerialPortAdapter Adapter)
```
or <br>
**C#**<br />
``` C#
JyeScope DSO.DSO112.DSO112 scope = new DSO.DSO112(SerialPortAdapter Adapter)
```
where `SerialPortAdapter` is object that use `IStreamResource` interface

You can also use static Initialization class to automatically get proper scope object:<br> 
**C#**<br />
``` C#
JyeScope scope = DSO.Initialization.GetScope(SerialPortAdapter Adapter)
```
## IScope interface overview:
-to be continued




