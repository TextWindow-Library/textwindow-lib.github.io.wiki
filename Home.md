# Welcome to the [textwindow-library.github.io](https://textwindow-library.github.io/ "Textwindow Library Github Page") wiki!
Here, you will find the JavaScript documentation for my TextWindow Library project.
___
### Note: All functions will return a true or false value depending on success.
___
#### Table of Contents
###### [TextWindow();](#textwindow-1)
###### [TextWindow.Initialize();](#textwindowinitialize-1)
###### [TextWindow.InitializeKeylogger();](#textwindowinitializekeylogger-1)
###### [TextWindow.Write();](#textwindowwrite-1)
###### [TextWindow.WriteLine();](#textwindowwriteline-1)
###### [TextWindow.Clear();](#textwindowclear-1)
###### [TextWindow.SkipLines();](#textwindowskiplines-1)
###### [TextWindow.Read();](#textwindowread-1)
###### [TextWindow.ReadKey();](#textwindowreadkey-1)
___
### TextWindow();
The TextWindow function doesn't have any arguments. 
If you call the TextWindow function, it will return true if the TextWindow has been initialized successfully, otherwise, false.
___
### TextWindow.Initialize();
The TextWindow.Initalize function has two arguments.
- Output
  - This argument takes the ID of a div where functions like Write, WriteLine, and Clear will be executed.
  - This argument is required.
- Input
  - This argument takes the ID of a div where functions like Read can display the currently stored data.
  - This argument is not required.  

Calling this function returns its success, and no other functions will execute without successfully initializing the TextWindow with the exception of the TextWindow() function, which returns whether or not the TextWindow has been initialized.
___
### TextWindow.InitializeKeylogger();
The TextWindow.InitializeKeylogger function doesn't have any arguments.
Calling this function requires the TextWindow to be Initialized before initializing the keylogger.
Returns true or false based on success.
___
### TextWindow.Write();
This function has one argument.
- Text
  - This argument should be a string, or variable with a string stored inside, or HTML 5 code.
  - This argument is required.  

This function writes the input *text* at the end of the contents of the div selected as output during the initialization stage.
Calling this function returns true or false based on success, TextWindow must be initialized successfully in order for this function to work.
___
### TextWindow.WriteLine();
This function has one argument.
- Text
  - This argument should be a string, or variable with a string stored inside, or HTML 5 code.
  - This argument is required.  

This function writes the input *text* at the end of the contents of the div selected as output during the initialization stage followed by an html <br> tag.
Calling this function returns true or false based on success, TextWindow must be initialized successfully in order for this function to work.
___
### TextWindow.Clear();
This function has no arguments.
This function replaces the inner HTML of the output div with an empty string.
Calling this function returns true or false based on success, TextWindow must be initialized successfully in order for this function to work.
___
### TextWindow.SkipLines();
This function has one argument.
- Lines
  - This argument decides how many lines will be skipped using <br> tags within the output div.
  - This argument is not required, and will default to one line if null.  

Calling this function returns true or false based on success, TextWindow must be initialized successfully in order for this function to work.
___
### TextWindow.Read();
This function has two arguments.
- Display
  - This argument takes a true or false value.
  - Setting this argument true requires the TextWindow to be initialized with an input div selected.
  - This argument is required.
- Output Function
  - This argument takes a string that contains the name of a function (Within the library, or your own).
    - Note: Instead of typing "myFunction();", you should only type "myFunction" or this will not load. Also, keep in mind that this must be a real function for the operation to pass.
  - This argument is required.  

Calling this function returns true or false based on success, TextWindow must be initialized successfully in order for this function to work. Output Function will be passed with one argument, which is the string characters within the accepted keys, (default A-Z and 0-9. This can be changed with the TextWindow.ChangeAcceptedKeys function). Backspace can be used to delete the last character typed as expected, and enter will finish the command and pass the string to the specified function. If display is enabled, then the input div will be updated to contain the contents of the string that is currently stored.
___
### TextWindow.ReadKey();
This function has one argument.
- Output Function
  - This argument takes a string that contains the name of a function (Within the library, or your own).
    - Note: Instead of typing "myFunction();", you should only type "myFunction" or this will not load. Also, keep in mind that this must be a real function for the operation to pass.
  - This argument is required.  

Calling this function returns true or false based on success, TextWindow must be successfully initialized in order for this function to work. Output function will be passed with one argument, where the argument is the keyCode of the first key pressed within the accepted list, (default A-Z and 0-9. This can be changed with the TextWindow.ChangeAcceptedKeys function).
___