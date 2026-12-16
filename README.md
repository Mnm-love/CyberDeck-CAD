# CyberDeck CAD

A lightweight, browser-based 3D STL viewer and simulator for exploring CyberDeck-inspired CAD models.

**[Launch the simulator](https://mnm-love.github.io/CyberDeck-CAD/)**

![CyberDeck CAD preview](https://opengraph.githubassets.com/1/Mnm-love/CyberDeck-CAD)

## Features

- View binary and ASCII STL mesh files
- Start with a built-in CyberDeck demo model
- Rotate models with drag or touch gestures
- Zoom with the mouse wheel or pinch gestures
- Toggle wireframe and auto-rotation
- Reset the camera to its default position

## Use the simulator

Visit the [live demo](https://mnm-love.github.io/CyberDeck-CAD/) and select **Open STL** to load a model from your device.

| Action | Control |
| --- | --- |
| Rotate | Drag or swipe |
| Zoom | Scroll or pinch |
| Toggle wireframe | **Wireframe** |
| Start or stop rotation | **Auto-Rotate** |
| Restore the starting view | **Reset** |
| Reload the demo model | **Load Demo** |

STL files are parsed locally in the browser. Uploaded models are not sent to a server.

## Run locally

No build step or external dependencies are required.

```bash
git clone https://github.com/Mnm-love/CyberDeck-CAD.git
cd CyberDeck-CAD
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).
