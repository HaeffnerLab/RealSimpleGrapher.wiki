Welcome to the RealSimpleGrapher wiki!

## About

RealSimpleGrapher is a pyqtgraph based live graphing interface that works with LabRAD experimental control using pylabrad. The focus is on simple, fast plotting with integrations for Labrad Datavault and ParameterVault servers.

## Who is using "The Grapher"?

* Hartmut Haeffner group at UC Berkeley
* Wes Campbell group at UCLA
* Andrew Jayich group at UCSB

## Getting started
### Requirements
The grapher requires [LabRAD](https://github.com/labrad/scalabrad) along with python using [pylabrad](https://github.com/labrad/pylabrad) and [pyqtgraph](http://www.pyqtgraph.org/documentation/introduction.html)


We also use Numpy and Scipy

### installation
The grapher is simply a graphical server that runs on LabRAD. The best way to get this server is to clone this repository onto your system and run the rsg.py in the main folder directly. Since the server is graphical you should not run it in a node of LabRAD such as the Scalabrad web node.  

### configuration setup
An example config file is included in the repository as GUIConfig.py.example . Simply delete the .example tag to make it a valid python file and edit away!

## Features
[DataVault Integration](https://github.com/HaeffnerLab/RealSimpleGrapher/wiki/DataVaultIntegration)

[ParameterVault Integration](https://github.com/HaeffnerLab/RealSimpleGrapher/wiki/ParameterVaultIntegration)

[Fitting](https://github.com/HaeffnerLab/RealSimpleGrapher/wiki/Fitting)

[Veritical/Horizontal lines](https://github.com/HaeffnerLab/RealSimpleGrapher/wiki/line_dragging)

[Multi-Window](https://github.com/HaeffnerLab/RealSimpleGrapher/wiki/multiwindow)

[Images](https://github.com/HaeffnerLab/RealSimpleGrapher/wiki/images)