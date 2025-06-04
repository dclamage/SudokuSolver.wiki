# Installation Guide
SudokuSolver is a set of portable files which require no installation. You will need a rudimentary understanding of what zip files are and how to extract them to a memorable location.

## Initial Setup
1. Download the [latest stable release](https://github.com/dclamage/SudokuSolver/releases) of SudokuSolver for your platform. Here's how to choose the correct download:  
- The **majority of Windows users** will want: [SudokuSolver-1.2.166-win-x64.zip](https://github.com/dclamage/SudokuSolver/releases/download/v1.2.166/SudokuSolver-1.2.166-win-x64.zip)
- Windows **ARM64** users (such as some rare **Surface Tablets**): [SudokuSolver-1.2.166-win-arm64.zip](https://github.com/dclamage/SudokuSolver/releases/download/v1.2.166/SudokuSolver-1.2.166-win-arm64.zip)
- Pre-M1 MacOS users (x64): [SudokuSolver-1.2.170-osx-x64.zip](https://github.com/dclamage/SudokuSolver/releases/download/v1.2.166/SudokuSolver-1.2.170-osx-x64.zip)
- M1+ MacOS users (ARM): [SudokuSolver-1.2.170-osx-arm64.zip](https://github.com/dclamage/SudokuSolver/releases/download/v1.2.166/SudokuSolver-1.2.170-osx-arm64.zip)
- Linux users (x64) (should work for most major distros): [SudokuSolver-1.2.166-linux-x64.zip](https://github.com/dclamage/SudokuSolver/releases/download/v1.2.166/SudokuSolver-1.2.166-linux-x64.zip)
2. Create a directory for the solver and extract all the files there.

## Using with f-puzzles
See [[Using f-puzzles.com Integration|fpuzzles-integration]] for instructions to integrate with f-puzzles. The instructions below are to run the solver in a standalone way without f-puzzles.

## Running the Program (Windows)
SudokuSolver is a command-line application, and it is out of scope of this document to teach you how to use the command-line tools for your operating system. You will need a rudimentary understanding of what a command window or terminal is, how to change directories within it, and how to run programs which are the in the current directory with command-line options. If you only want to use the f-puzzles integration, see the section above.

1. Open a command window by opening the start menu and typing `cmd` and pressing enter.
2. Change directory to where you extracted the zip file.
3. Type the following command:
```
SudokuSolverConsole
```
4. You should see a banner appear and it should enter listen mode (for [[f-puzzles.com Integration|fpuzzles-integration]]).

## Running the Program (OSX / Linux)
1. Open a terminal
2. Change directory to where you installed the dmg file.
3. Type the following command:
```
./SudokuSolverConsole
```
4. You should see a banner appear and it should enter listen mode (for [[f-puzzles.com Integration|fpuzzles-integration]]).
5. If you get a "`Permission denied`" error, then type the following command and try again:
```
chmod +x SudokuSolverConsole
```

## Updating
1. To update to a new [release](https://github.com/dclamage/SudokuSolver/releases), it is recommended to extract the files to a new directory. Once confirming the new release works for you, you can delete your old directory. (Unless, of course, you have file saved there that you'd like to keep).
    * **NOTE:** Extracting into the existing directory and replacing all files should work, but may cause issues if old files remain which are no longer used.
2. If using the [[f-puzzles.com Integration|fpuzzles-integration]], remember to update your user script as well.
3. [Join the Discord server](https://discord.gg/AEhpTG4z45) to receive notifications about new releases.

## What next
* [[Using f-puzzles.com Integration|fpuzzles-integration]] - Set up f-puzzles.com integration.
* [[Commandline Options|commandline-options]] - Learn about the various command-line options.