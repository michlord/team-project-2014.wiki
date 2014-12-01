**This is very "work in progress"...**

EngineApp uses `FrameListener` interface in order to call update and provide input to the game's `Scene`'s. The scenes are managed by a `SceneStack`.

A `Scene` could be anything from a game menu, pause screen to a gameplay screen. Each `Scene` can define its own `inputHandler`. It can request appropriate assets to be loaded and unloaded on `pushScene(...)`/`popScene()`. It knows how to render and update itself.

If the `inputHandler` is not defined then EngineApp doesn't process input for that scene. In order to provide `inputHandler` create an instance of it and overwrite `getInputHandler()` method to return a reference to it.

`render()` and `update()` return `bool` to indicate whether scenes that are lower on the stack should also be rendered/updated (`false` means yes).

A `Scene` can access `FrameContext` which is updated by the `EngineApp` to access frame delta time, window handle and EngineApp's `SceneStack`.