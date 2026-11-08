# Appeal_SDL2_Legacy_OpenGL_Graphics

An Appeal plugin project.

## Development status

This repository was separated from the Appeal beta development tree. Its build and installer configuration will be modernized before the first standalone release.

Generated binaries and intermediate objects are intentionally excluded from version control.


## Sprite-sheet animations

See [the module animation reference](../Docs/Animations.md) for Load_Animation,
selection, timing, Rotate, and Paste. Build within the Graphics module checkout;
the plugin uses the shared animation classes in ../src/Animations.h.

Input focus: when SDL2 Input is present, its APPEAL_INPUT_FOCUS hint selects Game or GUI. ImGui accepts mouse/keyboard/gamepad input only in GUI focus, selected with F1 or controller Back/View. The GUI is hidden in Game focus and shown in GUI focus when GUI visibility is enabled. Without Input, GUI input retains its normal enabled behavior.

## OpenGL backend

Renamed from Appeal_SDL2_Graphics to identify its SDL2/OpenGL 2.1 fixed-function renderer and ImGui OpenGL 2 backend. Existing local setup and test references use Appeal_SDL2_Legacy_OpenGL_Graphics. The original Git history and remote are retained. The separate Appeal_SDL2_Modern_OpenGL_Graphics plugin provides OpenGL 3.3 core shaders; see [backend selection](../Docs/OpenGL_Backends.md).
