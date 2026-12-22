Ruby Ship
=========
![Ruby Ship](/image/ruby_ship.png?raw=true)

[![Join the chat at https://gitter.im/stephan-nordnes-eriksen/ruby_ship](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/stephan-nordnes-eriksen/ruby_ship?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

Ruby Ship is a portable MRI Ruby environment for all platforms and all versions of MRI Ruby. It is not necessary to install Ruby on the computer.

The goal of Ruby Ship is to have one folder that contains Ruby and that is portable on all platforms. You can put this folder in any location and use the Ruby version in it. For example, you can put it on a USB stick.

Ruby Ship is useful when you develop Ruby applications for users who do not have Ruby. It is not necessary to install Ruby for these users.

You can copy the full folder into your project. Then use the supplied wrappers to run any Ruby script.

Ruby Ship also has tools to compile a different Ruby version. Thus, you can use Ruby versions other than the supplied binaries.



## Installation:

- Step 1: Download this repository.

- Step 2: Put the `bin` folder in the location that you want.

- Step 3: Use the ruby_ship wrappers in the same way as the usual `ruby` command.

- Step 4: Celebrate, and contribute to Ruby Ship!


## Usage:

In a command line environment, use one of these commands:
```
path/to/bin/ruby_ship.sh [your normal ruby args]
```
```
path/to/bin/ruby_ship.bat [your normal ruby args]
```

Example:

```
path/to/bin/ruby_ship.bat -e "puts 'Ruby Ship works!'"
```

To use the `gem` command:
```
path/to/bin/ruby_ship_gem.sh [your normal gem args]
```

Example:

```
path/to/bin/ruby_ship_gem.sh list
```


## Supplied versions of Ruby:

- Windows: 2.1.2p95 - Operates correctly
- Darwin (also known as OSx): 2.3.1p112 - Operates correctly
- Linux (Ubuntu): 2.1.2p95 - Operates correctly
- We will add more platforms.

## How to build a different Ruby version

It is easy to get a new version of Ruby:

1. Go to https://www.ruby-lang.org/en/downloads/.
2. Download the **tar.gz** file of the version that you want.
3. Run this command:

```
#For *nix
/tools/ruby_ship_build.sh path/to/source/ruby-X.Y.Z.tar.gz
```


**(The Windows build script does not operate at this time.)**

To build for Windows, you must have the [ruby one click installer](https://github.com/oneclick/rubyinstaller/). [Issue 3](https://github.com/stephan-nordnes-eriksen/ruby_ship/issues/3) tells you how to build other versions on Windows.
```
::For Windows
::THIS COMMAND DOES NOT OPERATE AT THIS TIME: /tools/ruby_ship_build.bat path/to/source/ruby-X.Y.Z.tar.gz
```

**Only for OSx:**

On OSx, you must relink many dylibs to make Ruby fully portable. Use the supplied script `auto_relink_dylib.rb` to do this. The script copies all the necessary dylibs into ruby_ship and relinks them. It also adds the dependencies of each dylib recursively. This is the only way to make Ruby fully portable on the OSx platform.

Run this script from the root of the directory. If you do not, the directories will not match.

```
ruby tools/auto_relink_dylibs.rb
#It is possibly satisfactory to use bin/ruby_ship.sh as an alternative to ruby.
#But we do not recommend this, because the script will change the Ruby that runs it.
```

The procedure is complete.

You can now use `ruby_ship.sh` or `ruby_ship.bat` with the Ruby version that you compiled. You can copy this environment (the full folder) to any location, and it will continue to operate. For example, you can supply it with your product or put it on a USB stick. It is not necessary to install Ruby again.

Note: You must compile Ruby with ruby\_ship\_build on the platform where you want to use it. You must do this only one time.

## Build requirements

To build on *nix, you must have these items:

- Build tools
- Other items are possibly necessary. We will add them to this list.

Darwin:
	`brew install libffi`
	

To build on Windows, you must have these items:

- **7-zip with command line tools** (http://www.7-zip.org/). Add it to the PATH variable.
- **nmake**. All versions of Visual Studio include nmake (http://www.visualstudio.com/). _NB: Install Visual Studio in the default location. If you do not, the script will not operate._

## Questions and suggestions

To ask a question or make a suggestion, open an issue on the repository.

## License:

MIT

## TODO:

- Supply binaries for all platforms. To compile from source, run the ruby\_ship\_compiler on your platform.
- Make an interactive build tool that shows you the different Ruby versions and lets you select one.
- Make an online builder that downloads the Ruby source and compiles it for you.
- Make an online repository of binaries. Then you can select and download one Ruby version, and it is not necessary to build it.
- Add more good features.
