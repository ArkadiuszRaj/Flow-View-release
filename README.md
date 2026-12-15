<p align="center">
  <img src="flow-view.svg" width="112" alt="Flow View">
</p>

<h1 align="center">Flow View</h1>

<p align="center">UML sequence diagrams, flowcharts and state machines from a script, saved as SVG and PNG</p>

Flow View draws diagrams from a script in the [Mermaid](https://mermaid.js.org) language, the one
Markdown documents carry in their `mermaid` blocks: **sequence diagrams**, **flowcharts**
(algorithms) and **state machines**. The script is typed on the left and drawn on the right,
again after every change; the picture is saved as **SVG** or **PNG**. A script in, a picture out:
in the window, or on the command line with `flow-view render`.

![The window of Flow View](img/window.png)

It is a program of the Start View family
([View-Launcher](https://github.com/ArkadiuszRaj/View-Launcher)): the same kind of program as the
viewers there (a page in the browser or in a window of its own, a small server on localhost,
the same packages), and its window follows the family's interface manifest
(`docs/manifest-interfejsu.md` of View-Shell). Start View shows it as a tile and starts it.

## What it does

- **Three kinds of diagram**, each started from a small example: a sequence diagram, a
  flowchart, a state machine. Mermaid's other diagrams (class, ER, Gantt…) are drawn too.
- **The diagram follows the script**: drawn a moment after the typing rests. An error is said
  with its line, the line is marked, and the last good picture stays.
- **Insert**: the pieces of syntax of the diagram's kind (a message, a loop, a decision, a
  transition…), put at the cursor from a panel or the **Diagram** menu, by mouse or by finger.
- **Scripts and Markdown documents**: a `.mmd` file is one diagram; a `.md` document has one in
  each of its `mermaid` blocks, edited one by one, the rest of the document left as it is.
- **SVG and PNG**: a vector picture with its texts as SVG text (Inkscape, browsers and office
  programs read it), or an image at 1 to 4 pixels per unit; with a white, a transparent or the
  theme's background; to a file or to the clipboard.
- **Themes and looks** of Mermaid (default, neutral, dark, forest, base; classic or hand-drawn).
- **Without the window**: `flow-view render motor.mmd -o motor.png`, for a build or a
  documentation job.
- English and Polish, dark and light, mouse and touch (44 px targets, gestures on the diagram).

The manual: docs/manual.md (English), docs/podrecznik.md
(Polish); in the window under **F1**.

## Running it

```sh
flow-view                   # opens the browser on the window
flow-view motor.mmd         # with a script (or a Markdown document) opened
flow-view --app             # in a window of its own (Edge, Chrome, Chromium; else the browser)
flow-view --no-open         # only the server: open the printed address yourself
flow-view --port 8123       # on that port (default: any free one)
```

The server stops 15 s after its last page is closed (with `--no-open`: on Ctrl+C). It listens on
`127.0.0.1` only and asks every request of its API for the **key** of that run, which the page
gets in the address the program opens (`/?k=…`): another user of the computer, another web page
or a program that guessed the port reads and writes nothing. `--host 0.0.0.0` serves the
network: whoever has the address with its key reads and writes your files, so on a trusted
network only.

### A script in, a picture out

```sh
flow-view render motor.mmd                 # motor.svg beside it
flow-view render motor.mmd -o motor.png    # a PNG (the format by the name)
flow-view render notes.md -f png           # notes-1.png, notes-2.png, …: a document's diagrams
flow-view render - < a.mmd > a.svg         # standard input to standard output
flow-view render motor.mmd --theme neutral --background white --scale 3 -o motor.png
```

Mermaid measures its texts in a browser, so the picture is drawn in a headless Edge, Chrome or
Chromium of the computer (`--browser PATH` or `FLOW_VIEW_CHROMIUM` name another); nothing is
fetched from the network. An error of the script is printed with its line and the exit code is 1.

## Installing

The packages are on the [latest release](https://github.com/ArkadiuszRaj/Flow-View-release/releases/latest)
(the `.deb`, the AppImage, the Windows installer and zip, the macOS tar.gz, each with a bundled
Node.js; the SHA-256 of every file is in its notes); the manual says how each is installed. From
this checkout: `make`, then `node bin/flow-view.js`, or `make packages`; see

The manual as PDF:
[Flow-View-manual.pdf](https://github.com/ArkadiuszRaj/Flow-View-release/releases/latest/download/Flow-View-manual.pdf),
[Flow-View-podrecznik.pdf](https://github.com/ArkadiuszRaj/Flow-View-release/releases/latest/download/Flow-View-podrecznik.pdf). A checkout built next to View-Launcher's is found
by Start View, which shows the tile with **Start**.

## Licence

Copyright © 2024–2026 Arkadiusz Raj. Freeware: free to use, also commercially, and to pass on
unmodified; no warranty. The full text: [LICENSE](LICENSE); the components of other authors in
a package and their licences (Mermaid, CodeMirror, React and the libraries Mermaid is built on):
its THIRD-PARTY-NOTICES. `src/view-shell/` is the View-Shell submodule (the family's shared code).
