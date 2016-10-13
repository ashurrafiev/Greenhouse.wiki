
**Greenhouse** is a 3D maze game with procedurally generated levels.

# Download

> The game requires Java 7 or later

Download the latest `Greenhouse.zip` from [Releases](https://github.com/ashurrafiev/Greenhouse/releases) and extract.

To play the game, double-click `Greenhouse.jar`.
See `readme.txt` for more info.

# Development

## Setting Up Development Project in Eclipse

The game uses the standard Eclipse builder.

The following instructions assume you don't have [XRB Engine](https://github.com/ashurrafiev/XRBEngine) set up. If you do, skip steps 1 and 3. You don't need to re-import XRBEngine.

### 0. Pre-requisites

You need [Eclipse](https://eclipse.org) and [JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) (1.7 or later). I am using Eclipse Mars.1, so you may want to use this or later to avoid any compatibility issues.

### 1. Clone the engine sources

Clone the repository from GitHub as usual.
You must keep the name of the directory and the project as `XRBEngine`.

If you don't want to use git, you can manually download a snapshot of the sources as a ZIP or TAR.GZ file from [XRBEngine Releases](https://github.com/ashurrafiev/XRBEngine/releases) and extract them into `XRBEngine` folder.

### 2. Clone the game sources

Clone the repository from GitHub to the same parent folder as `XRBEngine`.
I recomment to keep the name of the directory and the project as `Greenhouse`.

If you don't want to use git, you can manually download a snapshot of the sources as a ZIP or TAR.GZ file from [Greenhouse Releases](https://github.com/ashurrafiev/Greenhouse/releases) and extract them into `Greenhouse` folder in the same parent folder as `XRBEngine`.

### 3. Download engine libs

Download the latest `assets_and_libs.zip` from [XRBEngine Releases](https://github.com/ashurrafiev/XRBEngine/releases) and extract it into `XRBEngine` folder.
The file also includes assets for the engine examples in `example_assets` folder. You can delete this folder if you like, but you won't be able to run the examples.

### 4. Download game assets

Download the latest `Greenhouse.zip` from [Greenhouse Releases](https://github.com/ashurrafiev/Greenhouse/releases) and extract it into `Greenhouse` folder.

> In addition to assets, the archive contains the same libs as the engine, so you'll end up with duplicate library files in every project.
> This is done to simplify debugging and packaging of the game.

### 5. Import the project into Eclipse

Run Eclipse. Go to *File > Import...* and select *Existing Projects into Workspace* under the *General* category.
In the *Select root directory* box navigate to the parent folder of `XRBEngine` and `Greenhouse`. The projects should appear in the list, check them.
Uncheck *Copy projects into workspace*. Click *Next*.

If everything is done correctly, the projects should compile automatically and without errors.
Run `com.xrbpowered.greenhouse.GreenhouseClient` to check that the assets are loading okay.
