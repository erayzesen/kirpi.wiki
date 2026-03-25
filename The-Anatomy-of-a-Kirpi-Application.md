When you start a project with Kirpi, the first thing you need to know is that the application requires `load`, `update`, and `draw` callbacks to function. Additionally, you can optionally provide a config procedure to set up your application's parameters at startup. To launch your project, you trigger the `run` procedure, which takes these callback functions as arguments and initializes your application.

```nim
run(title:string,load: proc(), update: proc(dt:float), draw: proc(), config : proc (settings : var AppSettings)=nil)
```

```nim
# Example of the logic flow in Kirpi
proc load() =
  # Load assets like textures or sounds
  # Set initial variables

proc update(dt: float) =
  # Calculate physics, movement, and input
  # Use 'dt' to keep motion smooth

proc draw() =
  # Clear the screen and draw everything
  # Render textures and shapes

#Optional
proc config(settings : var AppSettings) =
  # Basic Application Configration Blocks

run ("My Application Title",load,update,draw,config)
#If you don't want to define a config procedure
#run ("My Application Title",load,update,draw)

```

## 1. Load Callback

The `load` procedure is the first callback triggered after the application starts. Its primary responsibility is to safely load resources like Textures, Sounds, and Fonts when your project begins. This stage is crucial because it answers the engine's question: "The core systems are ready and the window is open; what should I prepare next?" Naturally, it also handles any code blocks that need to be executed exactly once at startup.

## 2. Update Callback

Once the base components are ready and the `load` procedure has finished, it is time for the main loop. The `update` callback contains the code blocks that will run every single frame. When defining the update procedure, you must include a parameter named `dt` (delta time), which provides the duration of the current frame. This ensures your logic remains consistent regardless of the frame rate.

## 3. Draw Callback

The `draw` callback is dedicated to all visual rendering commands. This is where you use Graphics API methods to draw textures, shapes, and text. All rendering-related logic must reside here.


### Execution Order

When the application launches, the procedures are triggered in this specific order:

1. `load` (Once)

1. `update`

1. `draw`

As the application continues in its Main Loop, it consistently repeats the following sequence:

1. `update` (Logic)

1. `draw` (Rendering)

## Config (Optional)
The config procedure is used to define the technical specifications of your application before it launches. It provides a settings object of type AppSettings, allowing you to override default values for performance, window management, and rendering quality.

#### Application Settings Breakdown:
* Performance & Debugging:
  * `AppSettings.fps`: Sets the target frames per second (default is 60)

  * `AppSettings.printFPS` & `AppSettings.printFrameTime`: Helpful debugging toggles to monitor performance in the console.

* Rendering Quality:
  * `AppSettings.defaultTextureFilter`: Defines how textures are scaled (e.g., `TextureFilterSettings.Linear` for smooth or `TextureFilterSettings.Nearest` for pixel art).

  * `AppSettings.antialias`: A boolean to enable or disable edge smoothing.
* Window Management:
  * `AppSettings.window.width` & `AppSettings.window.height`: Sets the initial resolution of the application window.

  * `AppSettings.window.minWidth` & `AppSettings.window.minHeight`: Sets the minimum allowable dimensions for the application window. This prevents the UI from breaking or becoming unusable if the user tries to resize the window to an extremely small scale.

  * `AppSettings.window.fullscreen` & `AppSettings.window.borderless`: Controls the window's display mode.

  * `AppSettings.window.resizeable`: Determines if the user can manually scale the window.

  * `AppSettings.window.alwaysOnTop`: If true, the window stays above all other OS windows.

* Branding:
  * `AppSettings.iconPath`: Path to a 32-bit RGBA PNG file to be used as the application icon.

## An Example File

```nim

var playerTexture: Texture
var hitSound: Sound
var musicSound: Sound
var menuFont: Font

var playerPosX: float
var playerPosY: float

var score: int = 0

proc load() =
  # Load textures from the resources directory
  playerTexture = newTexture("src/resources/player.png")

  # Load sound effects and background music
  # Note: Use SoundType.Stream for long audio files like music to save memory
  hitSound = newSound("src/resources/hit.mp3") 
  musicSound = newSound("src/resources/music.mp3", SoundType.Stream)

  # Load a TrueType font for UI rendering
  menuFont = newFont("src/menuFont.ttf")
  
  # Start background music loop
  musicSound.play()

  # Initialize positions relative to the window size after resources are loaded
  # Centering the player horizontally at the bottom of the screen
  playerPosX = window.getWidth() * 0.5 - playerTexture.width * 0.5 
  playerPosY = window.getHeight() - playerTexture.height * 2.0

proc update(dt: float) =
  var moveVel: float = 0
  
  # Check for keyboard input to determine movement direction
  if isKeyPressed(Key.LEFT): 
    moveVel = -1.0
  elif isKeyPressed(Key.RIGHT): 
    moveVel = 1.0

  # Apply movement to the player position
  playerPosX += moveVel

  # Screen boundary checks: Prevent the player from moving off-screen
  if playerPosX > window.getWidth().float - playerTexture.width.float:
    playerPosX = window.getWidth().float - playerTexture.width.float

  if playerPosX < 0:
    playerPosX = 0

  # Play a sound effect on mouse click
  if isMouseButtonPressed(MouseButton.LEFT):
    hitSound.play()

proc draw() =
  # Clear the screen with a specific background color
  clear(SkyBlue)
  origin() # Reset the coordinate system

  # Render the player 
  push()
  translate(playerPosX, playerPosY)
  draw(playerTexture, 0, 0)
  pop()

  # Render the score text on the screen
  push()
  translate(100, 100)
  draw(newText("Score: " & $score, menuFont), 0, 0, 24)
  pop()

proc config(settings: var AppSettings) =
  # All settings with default values
  settings.fps = 60
  settings.printFPS = false
  settings.printFrameTime = false

  settings.defaultTextureFilter = TextureFilterSettings.Linear
  settings.antialias = true
  
  settings.iconPath = "" # Should be a 32-bit RGBA PNG (The default is the kirpi logo)
  settings.window.width = 800   
  settings.window.height = 600  
  settings.window.borderless = false
  settings.window.resizeable = false
  settings.window.minWidth = 1
  settings.window.minHeight = 1
  settings.window.fullscreen = false
  settings.window.alwaysOnTop = false

# Run application
run("My Application Title", load, update, draw, config)


```