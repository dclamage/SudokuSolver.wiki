# f-puzzles.com Integration

## Initial Setup

 * Download the [latest release](https://github.com/dclamage/SudokuSolver/releases) of SudokuSolver for your platform.
 * Create a directory for the solver and extract all the files there.

## Install the user script

 * Download a user script extension for your web browser if you don't already have one:
   * Only tested using [Tampermonkey](https://www.tampermonkey.net/) which supports Chrome, Microsoft Edge, Safari, Opera Next, and Firefox.
   * For Firefox, [Greasemonkey](https://addons.mozilla.org/en-US/firefox/addon/greasemonkey/) should also work, but it is untested.
 * Open your browser and click the Tampermonkey icon in your plugins tray.
 * Choose the "Dashboard" option
 * Click the Utilities tab
 * Under "File" click the "Choose File" button under import
 * Browse to the folder where you extracted SudokuSolver and choose the `Fpuzzles-SudokuSolver.user.js` file.
 * Save the script.

## Start the SudokuSolver server:
 * Open a command window / terminal and change directory to where you extracted the zip/tarball.
 * Type the following command:
```shell
./SudokuSolverConsole --listen
```
 * You should see the following message:
```
Accepting connections from localhost:4545
Press CTRL + Q to quit.
```

## Connect
 * Open f-puzzles.com in your browser, optionally to a puzzle you already have saved
 * There should be a new "Connect" button on the top right of the page, above the "Mode: Setting" button.
   * If this button does not exist, ensure that the user script is installed and is active for the page and then refresh the page.
 * When you are ready to sync with the Solver and use the "true candidates" feature, click the "Connect" button
 * You should see a message similar to the following in your command window / terminal running the SudokuSolver server:
```
Client connected: ::1:57236
```
  * Shortly after connecting, candidates should appear in all empty cells.
    * These candidates are essentially the "union" of all solutions to the puzzle.
    * These are calculated using a brute force solver, and should be 100% accurate.
    * Choosing to give any of these candidates is guaranteed to not break the puzzle.
    * However, keep in mind that interaction between candidates is not guaranteed, such as seeing that 2 and 3 are possible in adjacent cells, and then creating a killer cage with sum 5 to encompass them. This may lead to no solutions because the solution involving the candidate 2 may not also involve the candidate 3.

## Feature Requests

 * I'd love to hear how you're using this feature! I have many improvements planned, but I'm happy to hear your suggestions so that I can prioritize ones that people want to use. So please let me know!
 * You can request a feature using the "Issues" tab in GitHub, or by contacting me on Discord: `rangsk#1098`