# Dokumentista

Dokumentti on jalostettu JAMK:in Ohjelmistotuotannon luennoitsijan Marko "narsuman" Rintamäen luomasta dokumenttipohjasta.


## Introduction

* The purpose of this document is to give a quick technical overview of this project.


## Used Technologies

* OpenGL ES 3.0
* GLSL
* C++
	* Was chosen to increase cross-platform portability.
* XML
* CMake
* Android
* Java
* JNI
	* Needed to interface the native code with Android Java code.
* Doxygen
	* Because why type things twice.


## Used Libraries

* GLM
	* For GL compatible linear algebra.
* RapidXml
	* For parsing XML.
* stb_image
	* For reading textures into GL compatible format.


## Development Environment

* Android Studio
* Android Devices
	* Android emulator does not support GLES 3, so testing must happen on a real device.
	* Tested using: Galaxy S5, Galaxy S5 Neo
* GIMP
	* At least for now.
* Git
* GitHub


## Code Style

* Default Android Studio style, with the following changes:
	* Tabs for indentation, not spaces.
	* When calling functions with parameters on multiple lines, the parameters should only be indented using one tab.


## Architecture

* [Class Diagram](Class-Diagram.md)

