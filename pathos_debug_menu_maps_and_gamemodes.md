# Goal: add an in-game debug window to Pathos (map selector + own gamemodes), using the existing `UiWindow` and `Painter`

## What we want

- Press **`M`** in game to open a window. `Esc` closes it.
- **Maps:** list every `.tmap` in `content/maps` and load one with a click.
- **Gamemodes:** list our own modes, pick one, and restart the map with it.
- Reuse `runtime::UiWindow` (`src/ui/widgets/UiWindow.h`). **No VGUI port.**

**Status:** this code has not been compiled or run.

## Background

- `EngineHost` already declares `windowBuild_`, but nothing was found that uses it.
- `UiWindow` already draws with our `ui::Painter`, and handles hover and clicks.
- Mouse release is already set in `screenInput`.
- Both new files are headers, so `CMakeLists.txt` stays unchanged.
- The second codebase's `GameRules` registry is only borrowed as an idea.

## 1. New file: `src/app/GameModes.h`

```cpp
#pragma once
#include <functional>
#include <string>
#include <vector>

namespace gamemode {

struct Context {                       // what a mode may ask the host to do
    std::function<void(const char*)> spawnAhead;
    std::function<void(const std::string&)> notify;
};

struct Mode {
    const char* name;
    void (*onMapStart)(Context&);
    void (*tick)(Context&, float dt);
};

inline float g_spawnTimer = 0.0f;

inline const std::vector<Mode>& All() {
    static const std::vector<Mode> modes = {
        {"Sandbox",
         [](Context& c) { c.notify("Sandbox"); },
         [](Context&, float) {}},
        {"Spawner",
         [](Context& c) { g_spawnTimer = 0.0f; c.notify("Spawner: one walker every 10 s"); },
         [](Context& c, float dt) {
             g_spawnTimer += dt;
             if (g_spawnTimer >= 10.0f) { g_spawnTimer = 0.0f; c.spawnAhead("npc_walker"); }
         }},
    };
    return modes;
}
}
```

**Add your own mode** by adding one entry to this list. Avoid self-registration: the linker can silently drop it from static libraries.

## 2. New file: `src/ui/widgets/MapList.h`

```cpp
#pragma once
#include <algorithm>
#include <filesystem>
#include <string>
#include <vector>
#include "core/GameDir.h"

inline std::vector<std::string> ListMaps() {
    std::vector<std::string> out;
    std::error_code ec;
    for (std::filesystem::directory_iterator it(GameDir::Root() + "/maps", ec), end;
         !ec && it != end; it.increment(ec))
        if (it->path().extension() == ".tmap")
            out.push_back(it->path().stem().string());
    std::sort(out.begin(), out.end());
    return out;
}
```

## 3. Changes in `src/app/EngineHost.cpp`

### Includes

```cpp
#include "app/GameModes.h"
#include "ui/widgets/MapList.h"
```

### Members (next to `windowBuild_`)

```cpp
runtime::UiWindow window_;
std::size_t mode_ = 0;
std::size_t mapPage_ = 0;
```

### Functions (inside the class)

```cpp
gamemode::Context modeContext() {
    return {[this](const char* c) { spawnFromShell(c); },
            [this](const std::string& t) { notify(t); }};
}

void openWindow(std::function<runtime::UiWindow::Content()> build) {
    windowBuild_ = std::move(build);
    capture_ = false;
    g_pMouseInput->SetMouseCaptured(false);
    ClearKeyState();
}

void closeWindow() {
    windowBuild_ = nullptr;
    window_.hide();
    captureMouse(true);
}

runtime::UiWindow::Content mainMenu() {
    runtime::UiWindow::Content c;
    c.title = "DEBUG";
    c.button("Maps", session_.mapName, true,
             [this] { mapPage_ = 0; windowBuild_ = [this] { return mapMenu(); }; });
    c.button("Gamemodes", gamemode::All()[mode_].name, true,
             [this] { windowBuild_ = [this] { return modeMenu(); }; });
    c.button("Close", "Esc", true, [this] { closeWindow(); });
    return c;
}

runtime::UiWindow::Content mapMenu() {
    runtime::UiWindow::Content c;
    c.title = "MAPS";
    const auto maps = ListMaps();
    constexpr std::size_t kPerPage = 8;
    for (std::size_t i = mapPage_ * kPerPage; i < maps.size() && i < (mapPage_ + 1) * kPerPage; ++i)
        c.button(maps[i], "", true, [this, name = maps[i]] {
            closeWindow();
            if (!loadMap(name)) reportProblem("map failed to load: " + name);
        });
    if (maps.empty()) c.text("No .tmap files found");
    if (maps.size() > kPerPage)
        c.button("Next page", "", true, [this, n = maps.size()] {
            mapPage_ = (mapPage_ + 1) % ((n + kPerPage - 1) / kPerPage);
        });
    c.button("Back", "", true, [this] { windowBuild_ = [this] { return mainMenu(); }; });
    return c;
}

runtime::UiWindow::Content modeMenu() {
    runtime::UiWindow::Content c;
    c.title = "GAMEMODES";
    for (std::size_t i = 0; i < gamemode::All().size(); ++i)
        c.button(gamemode::All()[i].name, i == mode_ ? "active" : "", true, [this, i] {
            mode_ = i;
            closeWindow();
            if (!session_.mapName.empty()) loadMap(session_.mapName);   // restart
        });
    c.button("Back", "", true, [this] { windowBuild_ = [this] { return mainMenu(); }; });
    return c;
}
```

## 4. Hook it into the frame

### a. Escape (top of the `if (event.a == K_ESCAPE)` block)

```cpp
if (windowBuild_) { closeWindow(); continue; }
```

### b. Open key (just after `if (false || !isPlaying()) continue;`)

```cpp
if (event.a == 'm' || event.a == 'M') {
    if (windowBuild_) closeWindow();
    else openWindow([this] { return mainMenu(); });
    continue;
}
if (windowBuild_) continue;   // no game keys while a window is open
```

### c. Stop the browser grabbing the mouse back

Change the left-click capture condition:

```cpp
if (event.b && event.a == MOUSE_BTN_LEFT && !capture_ && isPlaying() && !windowBuild_)
```

Change `canCapture`:

```cpp
const bool canCapture = isPlaying() && session_.map && !windowBuild_;
```

### d. Clicks (just before `screens_.update(screenInput);`)

```cpp
if (windowBuild_ && isPlaying()) {
    window_.show(windowBuild_());
    window_.update(screenInput);
}
```

### e. Drawing (after the notice block)

```cpp
if (windowBuild_ && isPlaying()) {
    const ui::UiDrawList& list = window_.Build(render::UiMeasure(w, h), w, h);
    graph.add({"game.window", 0, runtime::Globals::identity(screenInput.time),
               [&list](runtime::PassCtx& pc) { render::DrawUi(pc.ctx, pc.w, pc.h, list); }});
}
```

### f. Gamemode start (end of `loadMap`, just before it returns success)

```cpp
{ auto ctx = modeContext(); gamemode::All()[mode_].onMapStart(ctx); }
```

### g. Gamemode tick (after `session_.advance(...)`)

```cpp
if (simulationDt > 0.0f) {
    auto ctx = modeContext();
    gamemode::All()[mode_].tick(ctx, simulationDt);
}
```

## 5. Test checklist

- [ ] The project builds.
- [ ] `M` opens the window and frees the mouse.
- [ ] `Esc` closes the window without pausing.
- [ ] **Maps** lists `sa_arena`, and clicking it reloads the map.
- [ ] **Spawner**, with the menu closed, adds a walker after 10 seconds.

The walker will stand still, because the AI isn't hooked up yet.

## Later

- Register AI agents so spawned walkers move.
- Spawn the player, then add gamemode hooks for death and scoring.
