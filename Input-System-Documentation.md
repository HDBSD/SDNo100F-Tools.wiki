Abbreviations
* FF - Run an action and forget about it.

|Functions|Purpose |
|--|--|
|processInputs|Reads inputs and places them into the gameinputs table.|
|evaluateCommands|Checks if button combination is pressed, if a FF, excute action if not add/remove action to toggled commands list.|
|processCommands|Executes commands within toggled commands list.|
|registerAction|Registers an action against a button combination.|
|registerSubAction|Registers an action against a button combination when the parent is toggled.|
|registerMenu|Register menu against a key combination|
|inputViewer|Prints the digital input being either pressed or not.|