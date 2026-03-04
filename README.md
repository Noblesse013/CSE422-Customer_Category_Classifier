# CSE423 – Assignment 1: OpenGL Scene & Particle Simulation

## Overview
The file contains **two independent OpenGL/GLUT programs** written in Python using PyOpenGL.

| Task | Description |
|------|-------------|
| Task 1 | Animated rainy-day scene with a house, trees, and day/night toggle |
| Task 2 | Bouncing particle (dot) simulator with mouse/keyboard interactivity |

---

## Task 1 – Rainy House Scene

### Global State Variables

| Variable | Type | Purpose |
|----------|------|---------|
| `rain_drops` | `list` of `(x, y)` tuples | Flat list of alternating top/bottom endpoints for each rain drop |
| `rain_speed` | `float` | Base vertical speed of rain drops per frame |
| `rain_angle` | `float` | Horizontal tilt angle (degrees); controls left/right drift |
| `colors` | `dict` of `list` | Mutable RGB lists for scene elements (sky, wall, grass, rain, window) |
| `c_rates` | `dict` | Transition step sizes for each color channel during day/night change |
| `window_config` | `dict` | Window width, height, and title |

---

### Functions

---

#### `draw_background()`

```python
def draw_background():
    sky = colors["sky"]
    glClearColor(sky[0], sky[1], sky[2], 1.0)
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    add_soil()
    plant_tree()
```

**No conditions here. Step-by-step logic:**
1. Reads the current sky color from the mutable `colors["sky"]` list (changes during day/night).
2. `glClearColor(r, g, b, alpha)` — tells OpenGL what color to fill the screen with when cleared. Alpha `1.0` = fully opaque.
3. `glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)` — actually performs the clear:
   - `GL_COLOR_BUFFER_BIT` wipes all pixel colors to the clear color.
   - `GL_DEPTH_BUFFER_BIT` resets all depth values, preventing z-fighting from the previous frame.
4. Calls `add_soil()` and `plant_tree()` to paint ground and trees on top of the cleared background.

> **Key concept:** `glClearColor` only *sets* the color. `glClear` is what *executes* the clear. You must call both.

---

#### `add_soil()`

```python
def add_soil():
    ground_color = (0.595, 0.292, 0.001)
    glBegin(GL_TRIANGLES)
    glColor3f(*ground_color)
    glVertex2f(0,   0)
    glVertex2f(851, 0)
    glVertex2f(851, 358)
    glVertex2f(0,   0)
    glVertex2f(851, 358)
    glVertex2f(0,   358)
    glEnd()
```

**No conditions. Logic:**
- Draws a brown-filled rectangle by decomposing it into **two triangles** (6 vertices total).
- Both triangles share the diagonal from `(0,0)` to `(851,358)`.
- Triangle 1: bottom-left → bottom-right → top-right
- Triangle 2: bottom-left → top-right → top-left
- `GL_TRIANGLES` treats every group of 3 consecutive vertices as one triangle — 6 vertices = 2 triangles.

> **Why two triangles?** OpenGL's `GL_QUADS` is deprecated. Two triangles is the universal approach for any filled quadrilateral.

---

#### `plant_tree()`

```python
def plant_tree():
    garden = {"count": 14, "width": 63, "tree_start": 19, ...}
    i = 0
    while i < garden["count"]:
        x = garden["tree_start"] + i * garden["width"]
        glBegin(GL_TRIANGLES)
        ...
        i += 1
```

**Condition: `while i < garden["count"]`**
- Continues drawing trees as long as `i` is less than 14.
- Each iteration computes the X center of tree `i` as `19 + i * 63`, then draws a green triangle canopy at that position.
- `i` starts at 0, ends at 13 — produces exactly 14 trees evenly spaced across the ground.

---

#### `quadrilateral(left, right, bottom, top)`

```python
def quadrilateral(left, right, bottom, top):
    glBegin(GL_TRIANGLES)
    glVertex2f(left,  bottom)
    glVertex2f(right, bottom)
    glVertex2f(right, top)
    glVertex2f(left,  bottom)
    glVertex2f(right, top)
    glVertex2f(left,  top)
    glEnd()
```

**No conditions. Pure geometry helper:**
- Reusable function that draws any axis-aligned filled rectangle from 4 boundary values.
- Called by `draw_wall`, `draw_door`, `draw_window` to avoid repeating the same 6-vertex pattern.
- Triangle split:
  ```
  T1: (left,bottom) → (right,bottom) → (right,top)    [right half]
  T2: (left,bottom) → (right,top)   → (left,top)      [left half]
  ```

---

#### `draw_wall(left, right, bottom, top)`

```python
def draw_wall(left, right, bottom, top):
    col = colors["house_wall"]
    glColor3f(col[0], col[1], col[2])
    quadrilateral(left, right, bottom, top)
```

**No conditions:**
- Reads the mutable wall color (which changes during day/night transitions) and applies it before drawing.
- Delegates geometry to `quadrilateral()`.

---

#### `draw_roof(left, right, base, height_x, height_y)`

```python
def draw_roof(left, right, base, height_x, height_y):
    roof_color = (0.823, 0.221, 0.267)
    glColor3f(*roof_color)
    glBegin(GL_TRIANGLES)
    glVertex2f(left,  base)
    glVertex2f(right, base)
    glVertex2f(height_x, height_y)
    glEnd()
```

**No conditions:**
- Single triangle with a fixed red-ish color (never changes with day/night).
- The triangle: left-base corner → right-base corner → peak point (`height_x`, `height_y`).

---

#### `draw_door(left, right, bottom, top)`

```python
def draw_door(left, right, bottom, top):
    door_color = (0.54, 0.34, 0.14)
    glColor3f(*door_color)
    quadrilateral(left, right, bottom, top)
    glColor3f(0.0, 0.0, 0.0)   # knob color = black
    glPointSize(6)
    glBegin(GL_POINTS)
    glVertex2f(right - 6, (bottom + top) / 2)
    glEnd()
```

**No conditions. Two-step drawing:**
1. **Door body** — brown rectangle via `quadrilateral()`.
2. **Door knob** — a single black point drawn with `GL_POINTS` at:
   - X = `right - 6` (6 pixels from the right edge of the door)
   - Y = `(bottom + top) / 2` (exact vertical center of the door)
- `glPointSize(6)` makes the knob 6 pixels in diameter.

---

#### `draw_window(left, right, bottom, top)`

```python
def draw_window(left, right, bottom, top):
    quarter_w = (right - left) / 4
    quarter_h = (top - bottom) / 4
    glColor3f(*colors["window"])
    quadrilateral(left, right, bottom, top)
    glColor3f(0.3, 0.2, 0.1)
    glLineWidth(2.0)
    glBegin(GL_LINES)
    glVertex2f(left + quarter_w*2, bottom)   # vertical divider: bottom point
    glVertex2f(left + quarter_w*2, top)      # vertical divider: top point
    glVertex2f(left, bottom + quarter_h*2)   # horizontal divider: left point
    glVertex2f(right, bottom + quarter_h*2)  # horizontal divider: right point
    glEnd()
```

**No conditions. Two-step drawing:**
1. **Window pane** — colored rectangle (color changes with day/night).
2. **Cross divider** — two lines drawn inside the window:
   - Vertical line at horizontal midpoint (`left + 2*quarter_w` = exact center X).
   - Horizontal line at vertical midpoint (`bottom + 2*quarter_h` = exact center Y).
- `GL_LINES` treats every pair of vertices as one line segment — 4 vertices = 2 lines.

---

#### `architect()`

```python
def architect():
    house_info = {
        "wall": (151, 570, 87, 262),
        "roof": (102, 619, 262, 360, 382),
        "door": (321, 398, 87, 172),
        "win1": (184, 261, 199, 244),
        "win2": (459, 534, 199, 244)
    }
    draw_wall(*house_info["wall"])
    draw_roof(*house_info["roof"])
    draw_door(*house_info["door"])
    draw_window(*house_info["win1"])
    draw_window(*house_info["win2"])
```

**No conditions. Acts as a scene orchestrator:**
- Encapsulates all house coordinates in one dictionary — easy to modify positions without touching individual draw functions.
- `*` unpacks the tuple as positional arguments to each draw function.
- Drawing order matters: wall first (background), then roof, door, windows on top.

---

#### `init_rain()`

```python
def init_rain():
    global rain_drops
    for i in range(100):
        r = random.randint(15, 25)
        x = random.uniform(0, window_config["width"])
        y = random.uniform(0, window_config["height"])
        rain_drops.append((x, y))
        rain_drops.append((x, y - r))
```

**No conditions. Initialization logic:**
- Runs once before the main loop to pre-populate `rain_drops`.
- Each iteration appends **two tuples** for one drop:
  - `(x, y)` = top of the rain streak
  - `(x, y - r)` = bottom of the rain streak (lower by `r` pixels)
- After 100 iterations: `rain_drops` has 200 entries (100 pairs).
- Drop length `r` is random between 15–25 pixels.

---

#### `draw_rain()`

```python
def draw_rain():
    col = colors["rain"]
    r = 0
    while r < len(rain_drops):
        x0, y0 = rain_drops[r]
        x1, y1 = rain_drops[r + 1]
        glLineWidth(1.5)
        glColor3f(col[0], col[1], col[2])
        glBegin(GL_LINES)
        glVertex2f(x0, y0)
        glVertex2f(x1, y1)
        glEnd()
        r += 2
```

**Condition: `while r < len(rain_drops)`**
- Iterates while `r` is a valid index in the list.
- Steps by 2 (`r += 2`) because each drop occupies two consecutive list slots.
- `rain_drops[r]` = top point, `rain_drops[r+1]` = bottom point of the same drop.
- Draws each drop as a thin (`glLineWidth(1.5)`) line segment using `GL_LINES`.

---

#### `animate()` — Task 1

This is the most logic-heavy function. It moves every rain drop every frame.

```python
def animate():
    i = 0
    while i < len(rain_drops):
        drop_top_x,    drop_top_y    = rain_drops[i]
        drop_bottom_x, drop_bottom_y = rain_drops[i + 1]

        drop_speed = rain_speed + (i % 10) * 0.05
        horizontal = rain_angle * 0.05

        drop_top_y    -= drop_speed
        drop_bottom_y -= drop_speed
        drop_top_x    += horizontal
        drop_bottom_x += horizontal
```

**Step 1 — Speed variation:**
- `drop_speed = rain_speed + (i % 10) * 0.05`
- `i % 10` cycles 0–9 across drops, adding a tiny extra speed (0–0.45) so not all drops fall at identical rates.

**Step 2 — Move down + sideways:**
- Subtract `drop_speed` from Y → drops fall downward.
- Add `horizontal` (`rain_angle * 0.05`) to X → drops drift left or right depending on angle sign.

---

**Condition Block 1 — Respawn below screen:**

```python
        if drop_bottom_y < -10:
            drop_top_y    = random.uniform(window_config["height"], window_config["height"] + 50)
            drop_bottom_y = drop_top_y - random.randint(15, 25)
            drop_top_x    = random.uniform(0, window_config["width"])
            drop_bottom_x = drop_top_x + rain_angle * 0.5
        else:
            drop_bottom_x = drop_top_x + rain_angle * 0.5
```

- **`if drop_bottom_y < -10`** — checks if the *entire* drop (including its bottom tip) has exited below the window.
  - `-10` gives a small buffer so the drop fully disappears before respawning (avoids a visible "jump").
  - **THEN:** Reset the drop just above the window top (random Y between `height` and `height+50`), random X, new random length. The bottom X is initialized with `rain_angle * 0.5` tilt to match the current rain direction visually from the moment it spawns.
- **`else`** — drop is still somewhere on screen.
  - Only update `drop_bottom_x` to keep it correctly offset from `drop_top_x` based on current tilt.
  - This is critical: when the angle changes mid-flight, the `else` realigns the bottom endpoint horizontally on every frame so the drop looks straight at the current angle.

---

**Condition Block 2 — Wrap drops at horizontal edges:**

```python
        if drop_top_x < -20 or drop_bottom_x < -20:
            drop_top_x    = random.uniform(window_config["width"] - 20, window_config["width"])
            drop_bottom_x = drop_top_x + rain_angle * 0.5
        elif drop_top_x > window_config["width"] + 20 or drop_bottom_x > window_config["width"] + 20:
            drop_top_x    = random.uniform(-20, 0)
            drop_bottom_x = drop_top_x + rain_angle * 0.5
```

- **`if drop_top_x < -20 or drop_bottom_x < -20`** — checks if *either* endpoint drifted off the **left** edge by more than 20 pixels.
  - The `-20` buffer ensures the drop is fully invisible before wrapping (no visible teleport).
  - `or` is used because a tilted drop has top and bottom at different X positions — either endpoint going offscreen is enough reason to wrap.
  - **THEN:** Teleport the drop near the **right** edge (`width - 20` to `width`), maintaining current tilt for the bottom X.
- **`elif drop_top_x > width + 20 or drop_bottom_x > width + 20`** — only checked if the left condition was false (drop is not off the left side). Checks the **right** edge.
  - **THEN:** Teleport the drop near the **left** edge (`-20` to `0`), maintaining tilt.
- If neither edge condition fires, the drop is within horizontal bounds — no wrapping needed.

---

#### `adjust_rain(key, x, y)`

```python
def adjust_rain(key, x, y):
    global rain_angle, rain_speed
    prev_angle = rain_angle
    prev_speed = rain_speed
    actions = {GLUT_KEY_LEFT: -0.75, GLUT_KEY_RIGHT: 0.75}

    if key in actions:
        rain_angle += actions[key]
        if rain_speed >= 0.8:
            rain_speed -= 0.25
        else:
            rain_speed += 0.25
    if abs(rain_angle) >= 15:
        rain_angle = prev_angle
    if rain_speed >= 1:
        rain_speed = prev_speed
    glutPostRedisplay()
```

**Condition 1 — `if key in actions`**
- Checks if the pressed key is either `GLUT_KEY_LEFT` or `GLUT_KEY_RIGHT` (defined in the `actions` dict).
- **IF** neither arrow key was pressed (e.g., F1, F2) → this entire block is skipped; no angle/speed change occurs.
- **IF** a matching key was pressed → `rain_angle += actions[key]` adds `-0.75` (left) or `+0.75` (right) to tilt.

**Condition 2 — `if rain_speed >= 0.8` (nested inside Condition 1)**
- Decides which direction to toggle speed whenever an arrow key is pressed.
- **IF** `rain_speed >= 0.8` → subtract 0.25 (slow down). Prevents speed from being high while angle is changing significantly.
- **ELSE** (`rain_speed < 0.8`) → add 0.25 (speed up). Allows speed to recover on the next arrow press.
- Effect: every arrow key press alternates between a faster and slower speed — speed toggles are tied to tilt presses.

**Condition 3 — `if abs(rain_angle) >= 15`**
- After updating, checks if the angle exceeded ±15 degrees.
- `abs()` collapses both positive (right tilt) and negative (left tilt) into a single comparison.
- **IF** exceeded → restore `rain_angle = prev_angle` (saved before the update). Effectively cancels the change and locks the angle at its pre-press value.
- **IF** not exceeded → angle remains updated.

**Condition 4 — `if rain_speed >= 1`**
- After the speed toggle, checks if speed went too high.
- **IF** `>= 1` → restore `rain_speed = prev_speed`. Same rollback pattern as angle.
- Ensures speed stays strictly below 1.0.

---

#### `earthrotate(key, x, y)`

```python
def earthrotate(key, x, y):
    ...
    if key == b'6':
        ch = 0
        while ch < 3:
            sky[ch] = max(night["sky"][ch], sky[ch] - cr["sky"])
            ...
            ch += 1
        ...
    elif key == b'7':
        ...
```

**Condition 1 — `if key == b'6'`**
- `b'6'` is the byte representation of the `6` key (ASCII 54). Triggers night transition.
- Every time `6` is pressed, each RGB channel shifts one step darker toward night targets.
- **THEN — night mode inner logic:**
  - **`while ch < 3`** — loops over R, G, B channel indices (0, 1, 2).
  - **`sky[ch] = max(night["sky"][ch], sky[ch] - cr["sky"])`**
    - Subtracts the step value `cr["sky"]` from the current channel.
    - `max(floor, reduced_value)` — if the subtraction would go below the night target, it clamps exactly to the night floor. This prevents the sky from going blacker than intended.
  - Same clamped-subtraction pattern for `wall` and `grass` channels (they darken).
  - **Rain:** `min(1.0, rain[ch] + cr["rain"])` — rain gets *brighter* at night (simulates visible rainfall against dark sky). `min` caps at 1.0 so no channel exceeds maximum brightness.
  - **Window:** shifts toward warm yellow — `win[0]` (red) increases, `win[1]` (green) slightly increases, `win[2]` (blue) decreases — simulating interior light visible through glass at night.

**Condition 2 — `elif key == b'7'`**
- Only evaluated if `key != b'6'`. Triggers day transition (mirror of night).
- **THEN — day mode inner logic:**
  - **`while ch < 3`** — same channel loop.
  - **`sky[ch] = min(day_sky[ch], sky[ch] + cr["sky"])`**
    - Adds step to brighten the sky back toward day color.
    - `min(ceiling, brightened_value)` — prevents exceeding the day sky target.
  - Wall, grass: clamped addition back toward day targets.
  - **Rain:** `max(floor, rain[ch] - cr["rain"])` — rain returns to its original blue tint (less bright). `max` floors it at the daytime rain color.
  - **Window:** color reverses toward the day blue tint.

> **Key insight:** `if/elif` means only one branch fires per keypress. Pressing both keys simultaneously is impossible in practice, and `elif` cleanly separates the two transition directions into mutually exclusive branches.

---

#### `FPS()`

```python
def FPS():
    w, h = window_config["width"], window_config["height"]
    glViewport(0, 0, w, h)
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    glOrtho(0.0, w, 0.0, h, 0.0, 1.0)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
```

**No conditions. Projection setup — runs every frame:**
1. `glViewport(0, 0, w, h)` — maps the OpenGL NDC space to the full window pixel area.
2. `glMatrixMode(GL_PROJECTION)` — switches active matrix stack to the projection matrix.
3. `glLoadIdentity()` — resets it to identity. Without this, `glOrtho` calls would compound across frames, breaking the projection.
4. `glOrtho(0, w, 0, h, 0, 1)` — sets 2D orthographic projection: `(0,0)` = bottom-left, `(w,h)` = top-right.
5. `glMatrixMode(GL_MODELVIEW)` + `glLoadIdentity()` — switches back to modelview and resets it, ready for object drawing.

---

#### `show_screen()`

```python
def show_screen():
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    glLoadIdentity()
    FPS()
    draw_background()
    plant_tree()
    architect()
    draw_rain()
    glutSwapBuffers()
```

**No conditions. Display callback — fixed draw order:**
1. Clear both buffers to start a fresh frame.
2. Reset modelview matrix identity.
3. `FPS()` — set up 2D orthographic projection.
4. Draw from back to front: background (sky+ground) → trees → house → rain (on top of everything).
5. `glutSwapBuffers()` — flip the completed back buffer to the screen.

> Draw order matters: anything drawn later paints over what was drawn earlier — rain appears in front of the house.

---

### GLUT Setup (Task 1)

```python
glutInit()                              # initialize GLUT
init_rain()                             # pre-populate rain_drops
glutInitDisplayMode(GLUT_RGBA)          # double-buffered RGBA mode
glutInitWindowSize(720, 760)
glutCreateWindow(b"Task 1")
glutDisplayFunc(show_screen)            # display callback
glutKeyboardFunc(earthrotate)           # ASCII key callback
glutSpecialFunc(adjust_rain)            # arrow key callback
glutIdleFunc(animate)                   # continuous update callback
glutMainLoop()                          # start event loop (blocks)
```

---

## Task 2 – Bouncing Particle Simulator

### Global State Variables

| Variable | Type | Purpose |
|----------|------|---------|
| `dot` | `list` of `dict` | Each entry has keys `x`, `y`, `vx`, `vy`, `r`, `g`, `b` |
| `speed` | `float` | Global speed multiplier applied to every particle's velocity |
| `paused` | `bool` | When `True`, particle positions are frozen |
| `blinking` | `bool` | When `True`, all dots blink by toggling visibility every 30 frames |
| `frame` | `int` | Frame counter incremented each idle cycle when blinking is on |
| `resolution` | `dict` | Window width and height (1670 × 1670) |

---

### Functions

---

#### `collsioncheck(pos, vel, min_bound, max_bound)`

```python
def collsioncheck(pos, vel, min_bound, max_bound):
    if pos < min_bound:
        pos = min_bound + (min_bound - pos)
        vel = -vel
    elif pos > max_bound:
        pos = max_bound - (pos - max_bound)
        vel = -vel
    return pos, vel
```

**Condition 1 — `if pos < min_bound`**
- Fires when the particle crosses the **lower/left** boundary (X < 0 or Y < 0).
- The particle has overshot the wall by `(min_bound - pos)` units.
- **Position reflection:** `pos = min_bound + (min_bound - pos)`
  - Places the particle back *inside* the boundary by the same distance it overshot.
  - Example: `min_bound=0`, `pos=-5` → `new_pos = 0 + (0 - (-5)) = 5`. Particle reappears 5 units inside.
- **Velocity flip:** `vel = -vel` — reverses direction; particle now moves away from the wall.

**Condition 2 — `elif pos > max_bound`**
- Only evaluated if `pos >= min_bound` (Condition 1 was false). Fires when particle crosses the **upper/right** boundary.
- **Position reflection:** `pos = max_bound - (pos - max_bound)`
  - Mirrors the overshoot back inward.
  - Example: `max_bound=1670`, `pos=1675` → `new_pos = 1670 - (1675 - 1670) = 1665`. Particle reappears 5 units inside.
- **Velocity flip:** same — reverses direction.

**If neither condition fires:**
- Particle is within bounds. `pos` and `vel` are returned unchanged.

> **Why reflect instead of clamp?** Clamping (`pos = min_bound`) would make the particle stick to the wall and stop. Reflection preserves kinetic energy — the particle bounces naturally with the correct overshoot distance.

---

#### `is_visible()`

```python
def is_visible():
    if not blinking:
        return True
    fps = frame % 60
    if fps < 30:
        return True
    else:
        return False
```

**Condition 1 — `if not blinking`**
- Checks if blinking mode is OFF.
- **IF** `blinking` is `False` → immediately return `True`. Dots are always shown. The `frame % 60` logic below is never even reached — short-circuit exit.
- **IF** `blinking` is `True` → fall through to the cycling logic.

**Condition 2 — `if fps < 30`**
- `fps = frame % 60` maps the ever-growing `frame` counter into a repeating 0–59 cycle.
- **IF** `fps < 30` (first half of the cycle, frames 0–29) → return `True` → dots are **visible** this frame.
- **ELSE** (`fps >= 30`, frames 30–59) → return `False` → dots are **invisible** this frame.
- Combined: dots appear for 30 frames, disappear for 30 frames, repeat → blink effect.
- `frame` is only incremented when `blinking` is `True` (see `animate()`), so the counter only advances during blink mode.

---

#### `renderdots()`

```python
def renderdots():
    glPointSize(10)
    glBegin(GL_POINTS)
    for p in dot:
        glColor3f(p['r'], p['g'], p['b'])
        glVertex2f(p['x'], p['y'])
    glEnd()
```

**No conditions. Rendering logic:**
- `glPointSize(10)` — each dot is rendered as a 10-pixel square (or circle if `GL_POINT_SMOOTH` were enabled).
- `for p in dot` — iterates every particle dictionary in the `dot` list.
- `glColor3f(p['r'], p['g'], p['b'])` inside `glBegin`/`glEnd` sets per-vertex color. Each dot carries its own random color stored at spawn time.
- `glVertex2f(p['x'], p['y'])` — places the dot at the particle's current position.
- All vertices between `glBegin(GL_POINTS)` and `glEnd()` are rendered as individual colored points.

---

#### `update_particle(p)`

```python
def update_particle(p):
    p['x'] += p['vx'] * speed
    p['y'] += p['vy'] * speed
    p['x'], p['vx'] = collsioncheck(p['x'], p['vx'], 0, resolution['width'])
    p['y'], p['vy'] = collsioncheck(p['y'], p['vy'], 0, resolution['height'])
```

**No explicit conditions — delegates to `collsioncheck`:**
1. **Move:** update `x` by `vx * speed` and `y` by `vy * speed`. Faster `speed` → larger jump per frame.
2. **Bounce X axis:** call `collsioncheck` with bounds `[0, width]`. If the new `x` is out of bounds, both position and velocity are corrected and returned.
3. **Bounce Y axis:** same call for `y` with bounds `[0, height]`.
- The two `collsioncheck` calls are independent — a particle can simultaneously hit a corner and will bounce off both axes in the same frame.

---

#### `animate()` — Task 2

```python
def animate():
    global frame
    glutPostRedisplay()
    if paused:
        return
    if blinking:
        frame += 1
    for p in dot:
        update_particle(p)
```

**`glutPostRedisplay()` — unconditional, always first:**
- Marks the window dirty every idle cycle regardless of pause state. This ensures the display callback fires even when paused, keeping the window responsive and correctly showing the frozen frame.

**Condition 1 — `if paused: return`**
- Checks the global `paused` flag.
- **IF** `paused` is `True` → immediately return, skipping frame counting and position updates.
- The `glutPostRedisplay()` above already ran (by design), so the window still refreshes — it just shows the same frozen positions each frame.
- **IF** `paused` is `False` → continue to the logic below.

**Condition 2 — `if blinking: frame += 1`**
- Checks the global `blinking` flag.
- **IF** `blinking` is `True` → increment `frame`. Advances the blink cycle counter that `is_visible()` reads to alternate dot visibility.
- **IF** `blinking` is `False` → `frame` stays unchanged. `is_visible()` will always return `True` anyway (its first condition short-circuits), so not incrementing `frame` during non-blink mode has no visible effect and prevents unnecessary integer growth.

**`for p in dot: update_particle(p)` — no condition:**
- Iterates every particle and moves it. Only reached if `paused` is `False`.

---

#### `halt(key, x, y)`

```python
def halt(key, x, y):
    global paused
    if key == b' ':
        paused = not paused
```

**Condition — `if key == b' '`**
- `b' '` is the byte-string for the space bar (ASCII 32).
- **IF** space was pressed → toggle: `True → False` or `False → True`.
- **IF** any other ASCII key was pressed → condition is false, function exits with no effect. No `else` needed.
- `not paused` is a concise one-line boolean flip — equivalent to `if paused: paused = False; else: paused = True`.

---

#### `magik_key(key, x, y)`

```python
def magik_key(key, x, y):
    global speed
    if paused:
        return
    if key == GLUT_KEY_UP:
        speed = min(speed + 0.02, 0.3)
    elif key == GLUT_KEY_DOWN:
        speed = max(speed - 0.02, 0.02)
```

**Condition 1 — `if paused: return`**
- Guard clause: exits immediately if the simulation is paused.
- While paused, arrow key presses are intentionally ignored — you cannot change speed when particles are frozen.
- **IF** not paused → continue to key handling below.

**Condition 2 — `if key == GLUT_KEY_UP`**
- **IF** up arrow was pressed → `speed = min(speed + 0.02, 0.3)`
  - Adds 0.02 to speed.
  - `min(new_speed, 0.3)` — if the result exceeds 0.3, it is capped at 0.3 (one-line upper clamp). Without this cap, repeated up presses would make particles move infinitely fast.

**Condition 3 — `elif key == GLUT_KEY_DOWN`**
- Only evaluated if `key != GLUT_KEY_UP`.
- **IF** down arrow → `speed = max(speed - 0.02, 0.02)`
  - Subtracts 0.02 from speed.
  - `max(new_speed, 0.02)` — lower clamp. Speed never goes below 0.02; prevents particles from stopping completely.
- If any other special key is pressed (e.g., left/right arrow, F1), both conditions are false → no speed change.

---

#### `mclick(button, state, x, y)`

```python
def mclick(button, state, x, y):
    global blinking
    if state != GLUT_DOWN:
        return
    if paused:
        return
    if button == GLUT_RIGHT_BUTTON and not blinking:
        dot.append({...})
        glutPostRedisplay()
    elif button == GLUT_LEFT_BUTTON:
        blinking = not blinking
```

**Condition 1 — `if state != GLUT_DOWN: return`**
- GLUT fires `glutMouseFunc` twice per click: on press (`GLUT_DOWN`) and on release (`GLUT_UP`).
- **IF** the event is a release → return immediately. We only act on the press, not the release.
- **IF** `state == GLUT_DOWN` → continue. This is the actual click event we care about.
- Without this guard, every click would trigger twice — spawning two dots or toggling blink twice (netting no change).

**Condition 2 — `if paused: return`**
- Guard clause: while paused all mouse interaction is disabled.
- Prevents spawning dots or toggling blink while the simulation is frozen.
- **IF** not paused → continue.

**Condition 3 — `if button == GLUT_RIGHT_BUTTON and not blinking`**
- **Two sub-conditions joined by `and` — both must be true:**
  - `button == GLUT_RIGHT_BUTTON` — only react to right mouse button.
  - `not blinking` — dots can only be spawned when blink mode is OFF. The `and` short-circuits: if `blinking` is True, even a right-click is ignored for spawning.
- **THEN:** Create a new particle dict and append to `dot`:
  - `x = float(x)` — GLUT gives integer pixel X; converted to float for physics.
  - `y = float(resolution['height'] - y)` — **Y-axis flip**: GLUT `y=0` is the **top** of the window; OpenGL (after `glOrtho`) `y=0` is the **bottom**. Subtracting from height converts correctly.
  - `vx = random.choice([-1, 1])` — randomly starts moving either left or right at unit speed.
  - `vy = random.choice([-1, 1])` — randomly starts moving either up or down.
  - `r, g, b` — fully random color per dot, set once at spawn and never changed.
- `glutPostRedisplay()` — force an immediate redraw so the new dot appears instantly without waiting for the next idle cycle.

**Condition 4 — `elif button == GLUT_LEFT_BUTTON`**
- Only evaluated if Condition 3 was false (not a right-click into a non-blinking state).
- **IF** left button → `blinking = not blinking`. Toggles blink mode on or off unconditionally.
- Note: left-click always toggles blink regardless of the current blink state — no extra sub-condition needed.

---

#### `draw()`

```python
def draw():
    glClear(GL_COLOR_BUFFER_BIT)
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    glOrtho(0, resolution['width'], 0, resolution['height'], -1, 1)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    if is_visible():
        renderdots()
    glutSwapBuffers()
```

**Condition — `if is_visible()`**
- Calls `is_visible()` which returns `True` or `False` based on blink state and frame counter.
- **IF** `True` → call `renderdots()` → all dots are drawn this frame.
- **IF** `False` → skip `renderdots()` → screen stays cleared (black background, no dots visible) this frame.
- This produces the blink: frames where `is_visible()` returns `True` show dots; frames where it returns `False` show an empty screen.
- `glutSwapBuffers()` always runs regardless — even invisible frames must be presented so the window doesn't freeze on a stale image.

---

### GLUT Setup (Task 2)

```python
glutInit()
glutInitWindowSize(1670, 1670)
glutInitDisplayMode(GLUT_RGB | GLUT_DOUBLE)
glutCreateWindow(b"Task 2")
glutDisplayFunc(draw)
glutIdleFunc(animate)
glutMouseFunc(mclick)
glutKeyboardFunc(halt)
glutSpecialFunc(magik_key)
glutMainLoop()
```

---

## Keyboard / Mouse Controls – Quick Reference

### Task 1

| Input | Effect |
|-------|--------|
| `←` Arrow | Tilt rain left (decrease `rain_angle`) |
| `→` Arrow | Tilt rain right (increase `rain_angle`) |
| `6` | Gradually shift scene to night |
| `7` | Gradually shift scene to day |

### Task 2

| Input | Effect |
|-------|--------|
| `Space` | Pause / unpause all particles |
| `↑` Arrow | Increase global speed |
| `↓` Arrow | Decrease global speed |
| Right-click | Spawn a new bouncing dot at cursor |
| Left-click | Toggle blink mode on/off |

---

---

# Critical Quiz Questions

## OpenGL Primitives & Rendering

**Q1.** Why is a rectangle drawn using two `GL_TRIANGLES` instead of `GL_QUADS`?
> `GL_QUADS` is deprecated/removed in OpenGL 3.0+. Two triangles is the portable, modern practice regardless of OpenGL version, and it's how GPUs actually process geometry.

**Q2.** What is the exact vertex winding order used in `quadrilateral()`? Does winding matter here?
> Bottom-left → bottom-right → top-right (T1) and bottom-left → top-right → top-left (T2). Since `glEnable(GL_CULL_FACE)` is never called, winding doesn't affect visibility — both sides of every triangle are rendered.

**Q3.** What does `glBegin(GL_TRIANGLES)` require? Can you mix primitives inside one `glBegin`/`glEnd` block?
> No. Every 3 consecutive vertices form one triangle. You cannot mix `GL_LINES` and `GL_TRIANGLES` inside the same `glBegin`/`glEnd` pair — one primitive type per block.

**Q4.** What does `GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT` mean in `glClear()`?
> Bitwise OR of two flags. It clears both the color framebuffer (sets all pixels to the clear color set by `glClearColor`) and the depth buffer (resets depth values to maximum). Both must be cleared each frame to avoid artifacts from the previous frame.

**Q5.** In Task 2, `glColor3f` is called per-point inside the loop. If you called it once before `glBegin(GL_POINTS)`, what would happen?
> All points would share that single color. When `glColor3f` is called inside a `glBegin`/`glEnd` block, it sets the color for all subsequent vertices in that block — each `glVertex` inherits the most recently set color.

---

## GLUT Callbacks

**Q6.** What is the difference between `glutKeyboardFunc` and `glutSpecialFunc`?
> `glutKeyboardFunc` handles ASCII keys (letters, digits, space, etc.) and receives a `bytes` value (e.g., `b'6'`, `b' '`). `glutSpecialFunc` handles non-ASCII keys like arrow keys (`GLUT_KEY_LEFT`, `GLUT_KEY_UP`) and function keys — those that have no ASCII code.

**Q7.** What is the purpose of `glutIdleFunc`? When is it called?
> It registers a function called whenever GLUT's event queue is empty — effectively a continuous update loop for animation. It fires as fast as the CPU/GPU allows with no built-in FPS cap.

**Q8.** What does `glutPostRedisplay()` do and why is it needed inside `animate()`?
> It marks the window as needing a redraw, scheduling a call to the display callback on the next GLUT loop iteration. Without it, particle positions update internally but the screen never refreshes to show the new positions.

**Q9.** What does `glutSwapBuffers()` do? Why is double buffering (`GLUT_DOUBLE`) used?
> Swaps the back buffer (where you draw) with the front buffer (what the user sees). Double buffering prevents flickering — you draw a complete frame invisibly, then reveal it atomically, so the user never sees a half-drawn frame.

**Q10.** In `mclick()`, why is `y` converted using `resolution['height'] - y`?
> GLUT mouse coordinates have `y=0` at the **top-left** of the window, increasing downward. OpenGL's coordinate system after `glOrtho(0, w, 0, h, ...)` has `y=0` at the **bottom-left**, increasing upward. Subtracting from height flips the Y axis to match.

---

## Coordinate System & Projection

**Q11.** What does `glOrtho(0, width, 0, height, -1, 1)` set up?
> A 2D orthographic (parallel) projection where `(0,0)` is bottom-left and `(width, height)` is top-right. Objects do not shrink with distance — no perspective. The last two args (`-1, 1`) define the near and far Z clip planes.

**Q12.** What is the difference between `GL_PROJECTION` and `GL_MODELVIEW` matrix modes?
> `GL_PROJECTION` defines the camera's view volume — how the 3D scene maps onto the 2D screen. `GL_MODELVIEW` combines camera positioning and object world transforms — where objects are placed relative to the camera.

**Q13.** Why is `glLoadIdentity()` called after `glMatrixMode(GL_PROJECTION)`?
> To reset the projection matrix to identity before applying `glOrtho`. Without this, each frame's `glOrtho` call would multiply onto whatever was left from the previous frame, causing the projection to compound and drift into garbage.

---

## Rain System (Task 1)

**Q14.** How is each rain drop stored in `rain_drops`? How does the code iterate it?
> Each drop occupies **two consecutive list entries**: index `i` = top endpoint `(x, y)`, index `i+1` = bottom endpoint. `draw_rain()` and `animate()` both step with `r += 2` / `i += 2` to read pairs.

**Q15.** Why does the respawn condition check `drop_bottom_y < -10` instead of `drop_bottom_y < 0`?
> The `-10` buffer ensures the drop's bottom tip is fully offscreen before respawning. If `0` were used, the drop would teleport while its tip was still marginally visible at the window edge, creating a noticeable "jump."

**Q16.** How does `rain_angle` affect horizontal movement? What are its limits, and what enforces them?
> `horizontal = rain_angle * 0.05` is added to both X endpoints each frame, causing diagonal drift. Limits are ±15 degrees. Enforcement: `adjust_rain()` saves `prev_angle` before updating; if `abs(rain_angle) >= 15` after the update, it restores `prev_angle`, effectively cancelling the out-of-range change.

**Q17.** Why do the left/right wrap conditions use `or` between the two endpoint checks?
> A tilted drop has its top and bottom endpoints at different X positions. Either endpoint going offscreen is sufficient to wrap. `or` catches the edge case where only one endpoint has crossed the boundary while the other hasn't yet.

---

## Day/Night System

**Q18.** Why does `earthrotate()` use `max()` and `min()` instead of just adding/subtracting directly?
> To clamp each channel at its target boundary and create smooth step-by-step transitions. `max(floor, value - step)` prevents the channel from going below the night target; `min(ceiling, value + step)` prevents exceeding the day target. Without clamping, repeated presses would push colors beyond valid range.

**Q19.** Why are `colors` values stored as mutable `list` (not `tuple`)?
> `earthrotate()` modifies individual channels in-place with `sky[ch] = ...`. Tuples are immutable — index assignment on a tuple raises `TypeError`. Lists allow in-place element modification.

**Q20.** What is `c_rates` and why are different step sizes used for different elements?
> `c_rates` stores the per-keypress step size for each color type (sky: `0.05`, wall/grass: `0.02`, rain: `0.08`). Different rates create a natural-looking transition — sky darkens faster, walls and grass change more subtly — matching real-world perception of nightfall.

---

## Particle Simulator (Task 2)

**Q21.** Describe the elastic boundary reflection in `collsioncheck()`. Why reflect instead of clamp?
> Clamping would make the particle stick to the wall. Reflection formula: `new_pos = boundary + overshoot` (underflow) or `new_pos = boundary - overshoot` (overflow). This preserves the kinetic energy — particle travels the correct overshoot distance back inward, producing a physically correct bounce.

**Q22.** Trace through `collsioncheck(pos=-3, vel=5, min_bound=0, max_bound=100)`. What are the returned values?
> `pos < min_bound` fires: `pos = 0 + (0 - (-3)) = 3`, `vel = -5`. Returns `(3, -5)`. Particle is now 3 units inside the left wall, moving rightward.

**Q23.** How does blinking work across `animate()`, `is_visible()`, and `draw()`?
> `animate()` increments `frame` each idle cycle only when `blinking` is `True`. `is_visible()` computes `frame % 60`: returns `True` for 0–29, `False` for 30–59. `draw()` calls `renderdots()` only when `is_visible()` returns `True` — producing a 50% duty-cycle blink.

**Q24.** Why does `mclick()` check `if state != GLUT_DOWN: return` at the start?
> GLUT fires the mouse callback on both press (`GLUT_DOWN`) and release (`GLUT_UP`). Without this guard, every click triggers the action twice — doubling dot spawns or toggling blink twice per click (which would cancel itself out).

**Q25.** What prevents dots from being added while blinking is active? Why is this a compound condition?
> `if button == GLUT_RIGHT_BUTTON and not blinking` — both must be true. The `and not blinking` sub-condition explicitly blocks spawning in blink mode. It's compound because right-click serves a single purpose here (spawn), but that purpose is disabled in a specific state. The `elif` for left-click is separate — left-click always toggles blink regardless.

**Q26.** What would happen if `glutPostRedisplay()` were removed from `animate()` in Task 2?
> The display callback `draw()` would only fire once for the initial display. Particles would continue moving in memory but the screen would stay frozen on the initial blank state — no animation visible at all.

---

## Conceptual / Tricky

**Q27.** Both tasks call `glutMainLoop()` in the same file. What happens to Task 2?
> `glutMainLoop()` **blocks forever and never returns**. Task 2's code is placed after Task 1's `glutMainLoop()` call — it is unreachable dead code. In practice, both tasks would need to be separate Python scripts.

**Q28.** In `adjust_rain()`, `prev_angle` and `prev_speed` are saved before changes. What design pattern is this?
> A **rollback pattern**. After applying the change, if a clamp condition fires, the pre-change value is restored. This is simpler than computing the exact clamped limit — just snapshot, apply, and revert if out of range.

**Q29.** In `draw_door()`, the knob is at `right - 6` and `(bottom + top) / 2`. For `right=398`, `bottom=87`, `top=172`, what are the exact knob coordinates?
> `x = 392`, `y = (87 + 172) / 2 = 129.5`

**Q30.** What does `GLUT_RGBA` vs `GLUT_RGB | GLUT_DOUBLE` mean? Which is better for animation?
> `GLUT_RGBA` = RGBA color mode (default buffering). `GLUT_RGB | GLUT_DOUBLE` = RGB with explicit double buffering. `GLUT_DOUBLE` is better for animation — it prevents tearing and flickering. Task 2 uses `GLUT_DOUBLE` correctly; Task 1 uses `GLUT_RGBA` but still calls `glutSwapBuffers()` (works on most implementations since RGBA often defaults to double-buffered, but it's not explicit).

**Q31.** Why does `update_particle` call `collsioncheck` for both axes separately rather than once?
> X and Y boundaries are fully independent. A particle can simultaneously exceed horizontal and vertical bounds (e.g., hit a corner). Calling `collsioncheck` for each axis independently handles corner bounces correctly — both velocities are flipped and both positions are reflected in the same frame.

**Q32.** In `animate()` (Task 2), why is `glutPostRedisplay()` placed *before* the `if paused: return` check?
> Intentional design: even when paused, the display callback must still run to keep the window rendering the frozen frame. If `glutPostRedisplay()` were after the pause check, it would never be called while paused and the window could go blank or unresponsive.
