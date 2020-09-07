# Special Issues

### This page documents any special issues related to this work

## Flir One Pro Issues
### In order to run the IR portion of the Covid ID app, it requires that the user is using the [Flir One Pro camera](https://www.flir.com/products/flir-one-pro/).  And that as part of this work the current [Flir Mobile SDK](https://developer.flir.com/mobile/flirmobilesdk/)  is used.

Specifically the following 2 files must be downloaded as aar files which are imported as modules into the project.  The current codebase supplies these files as part of it.  HOWEVER, with changing hardware, aars may not support newer hardware and the developer is required to support and investigate these compatibility issues.   The [directory ](https://drive.google.com/drive/folders/1Ytmd7T-Up9QHGK0DNLn1cSQ5kmtxYhxB?usp=sharing) contains  the following FLIR Mobile android sdk files (2) as aar files.
* thermalsdk-relase.aar
* androidsdk-release.aar