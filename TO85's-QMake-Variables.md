TO85 defines variables for the Qt5 QMake system to customize the behavior (versions, destinations, etc.) of projects in the same universe.

# Variables

## TO85_HOST

* `TO85_HOST` is defined with four terms to describe a development environment host:
  * OS Family
  * OS Flavor
  * OS Base Version
  * Host Name

* Examples:
  * `Windows/10.0/19042/Monarch` - Tony's Lenovo ideaPad 3
  * `Linux/Ubuntu/20.04/Titan - VirtualBox on Monarch

## TO85_PROJECT

* `TO85_PROJECT` is defined by three terms to describe what project is being built:
  - Entity - Company, _et al_. Typically repository owner.
  - Code Base - Typically repository name.
  - Product- Named grouping of multiple related applications.
  - Executable- Name of target executable. 
    * Typically from `./src/apps`
      * Console
      * Desktop
      * Android
      * Service (Windows)
      * Daemon (Linux)

* Examples
  - `EIRC/INDI6/INDIface6/IfSearch6` - Console application wrapper for latest INDIface engine.
  - `TO85/FunStuff/DesktopGames/HungrySnakes` - Snakes chasing food on a grid, desktop based.
  - `TO85/FunStuff/AndroidGames/HungrySnakes` - Snakes chasing food on a grid, Android based.
  - `TO85/SIIU/.../TBD`

## TO85_USES

* TBD List of subprojects needed by TO85_PROJECT