Welcome to the sna-underworld wiki!

This has game engine extensions to URSYS, and was the basis for the simplified SNA architecture
_this codebase is a subrepo inside of the URSYS development monorepo_

## The Component System
SNA games are component-based modules that participate in a lifecycle. The lifecycle describes a typical game loop and is controlled by the MCP (game-mcp). The MCP module is the "master controller" of the game loop, and exports a HookGamePhase() function that can be used to attach functions to the lifecycle via `SNA_AddComponent(

SNA Components export a default object that contains the pre-lifecycle hooks needed to:
1. add its own component dependencies (AddComponent)
2. access the cold start configuration
3. hook into any SNA lifecycle hooks before Sthe system starts

After the above runs, then normal game operation begins. The startup is a bit horsey and I'd like to streamline it.
The bulk of interesting stuff in SNA is in `sna-underworld/app-source/game-boot.ts` which loads `game-launch.ts`

`game-launch.ts` is a modular loader of

- MCP - master game program game-mcp
- SYS_SCREEN - screen manager system-screen.ts
- MOD_RENDER - rendering engine render-mgr
- MOD_TEXTURE - texture manager texture-mgr
- MOD_VISUAL - sprite manager visual-mgr
- GAME - game loop to use from client/games dir

It's an SNA Component too, so it defines and exports a default `SNANewComponent()` object with:
- `SNA_AddComponent( { f_AddComponent} )`
- `SNA_PreConfig( cfgObj )`
- `SNA_PreHook()`

MCP
```ts
Init()
Start()
Stop()
HookGamePhase(phase, func)
```
Here are **manager modules**

STATE MGR
```ts
VIEW_STATE
PACK_PATH
DEF_SPR_NAME
PATHS
KEY_STATE
GetTimeState
GameTimeMS
RealFramelntervalMS
FramelntervalMS
FrameRate
SetFrameRate
FrameCount
IsFrameSlice
GetViewConfig
SetViewConfigUnsafe
GetPaths
main_container
ui_container
ui_ctrl_keys
GetHTMLConfig
GetKeyState
m_UpdateConsole
AttachKeyListeners
UpdateStateTimers
```

PIECE MANAGER
```ts
NewPiecelD
NewPiece
UpdateAll
ThinkAll
ExecuteAll
```

RENDER MANAGER
```ts
m_ PreRender
m_PostRender
m_CheckCaptureScreen
RP_AddVisual
RP_RemoveVisual
RP_SetFog
RP_GetScene
RP_SetBackgroundlmage
CaptureScreen
Initialize
DrawWorld
```

SCREEN MANAGER
```ts
GetViewport
ResizeViewport
Initialize
AddViewportStatus
m_DrawInputStats
AddInputStatus
DrawStatus
```

TEXTURE MANAGER
```
GetClone
GetTexture
Load
LoadAsync
PreloadTextures
```

VISUAL MANAGER
```
MakeSprite
MakeStarField
MakeGroundPlane
MakeSphere
MakeTextSprite
MakeRectangle
MakeCircle
MakeAreaCircle
MakeLine
VisualUpdates
```
Here are **sprite classes**
```ts
SNA SPRITE
constructor
update
_texLoaded
setTexture
(set) opacity
(get) opacity
setHeading
changeHeadingBy
setScale
getMapSize
getVisibleMapSize
getEffectiveScale
setTextureScaleFactor
getTextureScaleFactor
applyTextureScaleFactor
setZoom
getZoom
show
hide
```

SNA STARFIELD
```ts
constructor
makePointGeometry
setParallax
makeWorldClampFunctions
wrapCoordinates
trackXYZ
track
trackXY
TrackX
TrackY
```

Here are the **viewport** class and related utilities

VIEWPORT CLASS
```ts
constructor
initRenderer
_siZeGL
sizeWorldToViewport
initializeCameras
updateScreenCameras
setDimensions
dimensions
worldDimensions
updateWorldCameras
_handlePress
_handleRelease
_handleMove
_handleLeave
frameToWorld
track
aspectRatio
bgCam
worldCam
worldCam2D
worldCam3D
screenCam
WebGL
webGLCanvas
selectWorld2D
selectWorld3D
render
clear
clearDepth
captureScreen
info
```
VIEWPORT UTILS
```ts
GetFramingDistance
GetWorldUnitsVisible
ScreenToWorld
WorldToScreen
GetClickedVisual
_d
```