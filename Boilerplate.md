To begin with, you have to create a main file. I usually call my start scripts **main.py**.

```python
# everything pygame does, is stored in this single module
import pygame_gui as gui
# this is the whole pygame app
window = gui.Window()
# main loop
while True:
	# events
	window.getEvents(elements)
	# updating
	window.update()
```

This is the easiest way to conduct to a working pygame app.

For myself, i'm used to put every library in a global directory called '**libs/**' and mention this folder in the python environment. This way python automatically adds the whole folders content to its working environment.

For more information about working with [environment variables](https://docs.python.org/2/using/windows.html#excursus-setting-environment-variables) and the [**sys.path**](https://docs.python.org/2/using/windows.html#finding-modules) module, consider reading the [python documentation](https://docs.python.org/2/using/windows.html).
