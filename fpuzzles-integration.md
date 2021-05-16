# f-puzzles.com Integration

## Initial Setup
* Follow the [[Installation Guide|installation-guide]].

## Install the user script

 * Download a user script extension for your web browser if you don't already have one:
   * Only tested using [Tampermonkey](https://www.tampermonkey.net/) which supports Chrome, Microsoft Edge, Safari, Opera Next, and Firefox.
   * For Firefox, [Greasemonkey](https://addons.mozilla.org/en-US/firefox/addon/greasemonkey/) has been reported to work by some users, but it is not officially tested.
 * Open your browser and click the Tampermonkey icon in your plugins tray.
 * Choose the "Dashboard" option
 * Click the Utilities tab
 * Under "File" click the "Choose File" button under import
 * Browse to the folder where you extracted SudokuSolver and choose the `Fpuzzles-SudokuSolver.user.js` file.
 * Save the script.

## Start the SudokuSolver server:
 * The `--listen` command-line option starts the server.
 * You should see the following message:
```
Accepting connections from localhost:4545
Press CTRL + Q to quit.
```

## Feature Requests

 * I'd love to hear how you're using this feature! I have many improvements planned, but I'm happy to hear your suggestions so that I can prioritize ones that people want to use. So please let me know!
 * You can request a feature by [creating an issue](https://github.com/dclamage/SudokuSolver/issues), or by [joining the discord server](https://discord.gg/AEhpTG4z45).
 * Please look over the issues first to see if it already exists before creating a new one.