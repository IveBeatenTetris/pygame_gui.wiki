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

This is the most easiest way to conduct to a working pygame app.
