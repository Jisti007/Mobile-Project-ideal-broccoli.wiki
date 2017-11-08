# Dokumentista

Dokumentti on jalostettu JAMK:in Ohjelmistotuotannon luennoitsijan Marko "narsuman" Rintamäen luomasta dokumenttipohjasta.


## Introduction

* The purpose of this document is to give a quick technical overview of this project.


## Used Technologies

* OpenGL ES 3.0
* GLSL
* C++
	* Was chosen to increase cross-platform portability.
* CMake
* Android
* Java
* JNI
	* Needed to interface the native code with Android Java code.
* Doxygen
	* Because why type things twice.


## Development Environment

* Android Studio
* Android Devices
	* Android emulator does not support GLES 3, so testing must happen on a real device.
	* Tested using: Galaxy S5, Galaxy S5 Neo
* Git
* GitHub


## Architecture

* [Class Diagram](Class-Diagram.md)

