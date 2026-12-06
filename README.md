<h1 align="center">edu-blender</h1>

<p align="center">
  <b>Step-by-step 3D modelling lessons in the real Blender, for grade 9 (§4.2–4.5).</b><br>
  A Blender extension that locks the buttons a lesson does not need, opens the tools one by one with an explanation, and checks every step. It runs in desktop Blender 5.3 and in the browser.
</p>

<p align="center">
  <a href="https://github.com/zavada123/edu-blender/actions/workflows/pages.yml"><img alt="Build and deploy" src="https://github.com/zavada123/edu-blender/actions/workflows/pages.yml/badge.svg?branch=main"></a>
  <a href="https://zavada123.github.io/edu-blender/"><img alt="Live demo" src="https://img.shields.io/badge/demo-live-2ea44f?logo=githubpages&logoColor=white"></a>
  <a href="LICENSE"><img alt="License: GPL-3.0-or-later" src="https://img.shields.io/badge/license-GPL--3.0--or--later-blue.svg"></a>
  <img alt="Blender 5.3" src="https://img.shields.io/badge/Blender-5.3-e87d0d?logo=blender&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3-3776ab?logo=python&logoColor=white">
</p>

<p align="center">
  <a href="https://zavada123.github.io/edu-blender/"><b>Live demo</b></a> ·
  <a href="https://eduprostir.com/blender/"><b>On EduProstir</b></a> ·
  <a href="#installation">Installation</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#write-a-lesson">Write a lesson</a>
</p>

<p align="center">
  <a href="https://zavada123.github.io/edu-blender/"><img src="docs/screenshot.png" alt="edu-blender: Blender with the lesson bubble «Крок 2 з 4» next to the Rotate tool, the «Урок» panel and a highlighted tab of the properties editor" width="800"></a>
</p>

## Why

Blender is the tool that real 3D artists use, but its interface has hundreds of menus, buttons and keys. A student in grade 9 presses one wrong key and the model is gone. A simplified copy of Blender does not teach the real program.

`edu-blender` keeps the full Blender interface, with everything in its usual place. The buttons of operations that the lesson has not opened yet are grey and do not work. A bubble next to the 3D view says what to do and points to the button, and the lesson checks the result itself.

The student-facing interface is in Ukrainian. It was built for [EduProstir](https://eduprostir.com) (the trainer «3D у Blender» on `/blender/`).

## Features

- **The real Blender 5.3**, in the browser (WebAssembly + WebGPU) or on the desktop.
- **Locked interface:** the buttons of closed operations are grey (a wrapper of `draw()` of all Python menus, headers and panels), closed tools on the left toolbar are off, the shortcut keys of closed operations do not work, Outliner and Timeline are dimmed. Teacher mode gives back the usual Blender.
- **A lesson bubble with an arrow** to the button, drawn in the 3D view, and yellow frames around targets outside it: the **Item** tab of the sidebar, a Transform field, a tab of the properties editor. The frames follow the Blender layout, the interface scale and the scroll, so they stay in place at any window size.
- **Text markup** in tasks: button names, axis colours as in Blender, keys.
- **Automatic checks:** selection, view and side view, location, rotation and scale, render, save, STL export, copies and join, edit mode, extrude, materials, keyframes, playback.
- **Number keys 1/3/7/5** on the top row give the views (for laptops without a numpad).
- **Browser keys go to Blender:** Ctrl+S saves the project and not the page, F12 renders and does not open the developer tools.
- **Solved lessons in the account:** on the site a signed-in student has a tick for each solved lesson, and the teacher of the class sees the list.

### Lessons

| # | Lesson | Steps |
|---|---|---|
| 1 | Знайомство зі сценою | 6 |
| 2 | Збираємо брелок | 4 |
| 3 | Вигляди, камера і рендер | 7 |
| 4 | Копії та об'єднання | 7 |
| 5 | Режим редагування: піраміда | 7 |
| 6 | Матеріали: колір і метал | 8 |
| 7 | Анімація і файл для друку | 7 |

## Installation

### Desktop Blender 5.3

1. Build the zip: `blender --command extension build --source-dir edu_lessons --output-dir dist`.
2. Blender → Edit → Preferences → Get Extensions → ⌄ → Install from Disk → `dist/edu_lessons-0.1.0.zip`.
3. In the 3D view press N, open the «Урок» tab and select a lesson.

### Browser

The page runs on [heyputer/blender-wasm](https://github.com/heyputer/blender-wasm) (Blender 5.3, WebAssembly + WebGPU, GPL-2.0-or-later). The page gives the extension code to Blender with `--python-expr` and the lesson in the variable `EDU_LESSON`.

The page needs the headers `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp`. GitHub Pages does not send them, so `coi-serviceworker.js` adds them.

```bash
python tools/build_web.py && cd web && python -m http.server 8000
```

Deploy: `.github/workflows/pages.yml` (Settings → Pages → Source: GitHub Actions).

## Usage

| Address | Opens |
|---|---|
| `index.html` | the list of lessons |
| `index.html?lesson=lesson1` | a lesson |
| `index.html?lesson=lesson1&step=N` | a lesson from step N |
| `index.html?lesson=free` | free mode: the full Blender without a lesson |

### Events for the site

`bridge.py` writes a line `EDU_EVENT {json}` to stdout (in the browser build this is `Module.print`). `web/boot.js` catches these lines and sends them to the site through `BroadcastChannel("edu-blender")` and `window.opener.postMessage`.

### Solved lessons

A guest keeps the solved lessons only in the browser (`localStorage`, `edu-blender-done`). On the site a signed-in student has a separate list (`edu-blender-done:<student id>`) and the same list in the account: `GET` / `PUT /api/student/trainer-solved` with `trainer: "blender"`. The list of a guest does not go to the account. GitHub Pages has no API, so there the page works as for a guest.

## Write a lesson

A lesson is a file in `edu_lessons/lessons/*.json`. A new lesson needs no code: steps with text, a check and the button to highlight (`highlight`).

Task text markup:

| Markup | Shows |
|---|---|
| `**Item**` | a button or field name (bold yellow) |
| `[x]червону стрілку[/x]`, `[y]…[/y]`, `[z]…[/z]` | an axis colour, as in Blender |
| `[k]Ctrl+S[/k]` | a key |

The bubble draws the colours, and the «Урок» panel shows the text without markup.

### Inside the extension

| File | Does |
|---|---|
| `lock.py` | locks the closed buttons, tools and keys; teacher mode |
| `coach.py` | the bubble with the task and the arrow in the 3D view |
| `overlay.py` | yellow frames around targets outside the 3D view (`ptab:OBJECT`, `ptab:MATERIAL`, the Item tab) |
| `richtext.py` | the task text markup |
| `features.py` | what each lesson feature opens: operators, menus, tools, panels, fields |
| `course.py`, `checks.py`, `checks_extra.py` | the lesson flow and the step checks |
| `ui.py` | the «Урок» panel and our own Transform panel (the built-in one is in C, and Python cannot turn it off) |
| `bridge.py` | events for the page |

## Development

```bash
node --test tools/browser_guard_test.js   # browser keys on the page
blender --background --factory-startup --python tools/richtext_test.py   # task text markup

# Linux without a screen: Xvfb :99 &, then
XDG_RUNTIME_DIR=/tmp/xdg DISPLAY=:99 EDU_WALK=lesson1 EDU_SHOTS=out \
  blender --factory-startup -p 0 0 1400 860 --python tools/gui_walkthrough.py
XDG_RUNTIME_DIR=/tmp/xdg DISPLAY=:99 \
  blender --factory-startup --enable-event-simulate -p 0 0 1400 860 --python tools/lock_test.py
```

- `tools/gui_walkthrough.py` goes through a lesson in a Blender window and makes screenshots.
- `tools/hint_shots.py` makes screenshots of the hint of each step (bubble, arrow, frames) at different window sizes and scales (`EDU_UI_SCALE`).
- `tools/lock_test.py` checks that Tab and G are locked in a lesson, that key 1 gives the front view, and that everything works in teacher mode.

## License

The extension and page code is [GPL-3.0-or-later](LICENSE), as Blender. A changed version can be shared only under the same licence and with its source code. Third-party files have their own licences: the browser Blender from heyputer/blender-wasm is GPL-2.0-or-later, coi-serviceworker is MIT (see [`web/NOTICE.md`](web/NOTICE.md)).

The Blender name and logo are trademarks of the Blender Foundation. This project is not affiliated with the Blender Foundation and is not an official Blender product.
