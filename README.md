# Binding Bench Free Input Playground

A small, original Godot 4.5.1 project that demonstrates keyboard rebinding done carefully. Click a binding button and press a new key. A key that another action already uses is refused with a visible message. Escape cancels capture. Reset restores the defaults. A standard controller's left stick moves the same dot, with an adjustable dead zone and an enable switch, all operating on the engine `InputMap`.

Open `project.godot` in Godot 4.5.1 and run it. Use A/D or the left stick to move the dot. Run `test.gd` with `godot --headless -s test.gd` to execute the included engine checks.

Try it in a browser (desktop keyboard, WebGL2): https://ntoledo319.github.io/many-routes-binding-bench-demo/

This playground keeps settings in memory only. It has no save/load, network API or analytics; reloading resets the state. No physical controller has been tested; controller input in the checks is engine-generated.

It is the free sample of Binding Bench, a paid input remapping kit for Godot 4.5.1 with separate keyboard and controller slots per action, conflict refusal across devices, explicit Save/Discard, persisted settings and recovery from an unreadable settings file: https://binding-bench.itch.io/binding-bench

Licence: MIT (see `LICENSE`). Code and text were written with AI assistance and checked with the included tests.
