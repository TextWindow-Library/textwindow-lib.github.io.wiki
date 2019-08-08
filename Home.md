# Welcome to the [textwindow-library.github.io](https://textwindow-library.github.io/ "Textwindow Library Github Page") wiki!
## Here, you will find all of the available functions that can be used in the latest version of the TextWindow Library.
Here, you will find the JavaScript documentation for my TextWindow Library project.
---
### Note: All functions will return a true or false value depending on success.
---
#### Table of Contents
###### [TextWindow();](https://github.com/TextWindow-Library/textwindow-lib.github.io/wiki/Home#textwindow)
###### [TextWindow.Initialize();](https://github.com/TextWindow-Library/textwindow-lib.github.io/wiki/Home#textwindow-initialize)
---
### TextWindow(); [](#textwindow)
The TextWindow function doesn't have any arguments. If you call the TextWindow function, it will return true if the TextWindow has been initialized successfully.
---
### TextWindow.Initialize(); [](#textwindow-initialize)
The TextWindow.Initalize function has two arguments.
- Output
  - This argument takes the ID of a div where functions like Write, WriteLine, and Clear will be executed.
  - This argument is required.
- Input
  - This argument takes the ID of a div where functions like Read can display the currently stored data.
  - This argument is not required.
Calling this function returns its success, and no other functions will execute without successfully initializing the TextWindow with the exception of the TextWindow() function, which returns whether or not the TextWindow has been initialized.