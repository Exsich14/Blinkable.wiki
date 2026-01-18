To be honest, it's more of a framework for Tkinter than anything else. Below, I'll show you an example of code from the application, and then I'll explain what it does

```Python
from Blinkable.core import App

project = App(800, 600, "Blinkable App")
project.add_text("Welcome to Blinkable!", font=("Arial", 24))
project.add_button("Click Me", lambda: print("Button Clicked!"))
project.render()
```

## App()

This is the initialization of the project, or the entry point, so to speak. First, it specifies the width and height of the application window, and then the name of the window.

## add_text

This command adds text; first, the text itself is entered, and then the font. P.S: The default font is Arial

## add_button

This command adds a button. First, specify the text that will be written on it, and then specify the function that this button performs. However, if it is a single line, it is better to use lambda

## render()

This is one of the most important commands; it renders the window, and if it is not written, the window simply will not appear. It must be placed at the end of the script