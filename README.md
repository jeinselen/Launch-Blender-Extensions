# Launch Blender Extensions

Centralised hub for the Launch suite of Blender toolkits.

![3D render of an abstract B-shaped logo made up of blocks with some rounded corners in soft purples and yellow-oranges, text in the image reads Blender Toolkits from the Mograph team at Launch by NTT DATA](images/BlenderToolkits.jpg)

## Installation via Extensions Platform:

- Go to Blender Preferences > Get Extensions > Repositories > **＋** > Add Remote Repository
- Set the URL to `https://jeinselen.github.io/Launch-Blender-Extensions/index.json`
- Enable `Check for Updates on Start`
- Filter the available extensions for "Launch" and install as needed



## Installation via Drag-and-Drop:

- Click and drag one of the file links from the [repository list page](https://jeinselen.github.io/Launch-Blender-Extensions/) into Blender



## Installation via Download:

- Download the .zip file for a specific kit
- Drag-and-drop the file into Blender



These latter two methods will not connect to the centralised repository here on GitHub and updates will not be automatically available. If you don't need easy updates, don't want GitHub servers to be pinged when you start up Blender, or would just like to try some extensions without adding yet another repository to your Blender settings, this is the option for you.



# Available Toolkits:

## Launch Production Kit — General Utilities

![3D render of an abstract P-shaped logo made up of blocks with some rounded corners in soft blues, text in the image reads Production Kit from the Mograph team at Launch by NTT DATA](images/ProductionKit.jpg)

Extension documentation and bug reports — https://github.com/jeinselen/Blender-ProductionKit

- Audio Waveforms
  - Renders audio clips from the Sequencer (including child and parent sequences) as waveforms in the Dope Sheet, Timeline, Graph Editor, and NLA views
- BPM Overlay
  - Draws custom beat and measure markers over the Dope Sheet, Timeline, Graph Editor, NLA, and Sequencer
- Color Palette
  - Creates a color palette in the 3D Viewport sidebar using external plain text storage for easy multi-project usage and transport
- Cycle Transforms
  - Swaps position, rotation, and scale transforms between two or more selected objects
- Driver Functions
  - Adds custom value drivers and a GUI for setting them up, including eased interpolation, timeline values based on markers (including name matching with `markerMatch()`), random, wiggle, and curve-at-time functions
  - Utilities for find & replace, updating legacy drivers, and deleting orphaned drivers
- Driver Pickwhip
  - Adds the driver eyedropper and arm/connect options to property context menus, allowing free UI navigation between source and destination
- Easing Adjust
  - Graph Editor and Dope Sheet sidebar panel with keyframe easing overrides and presets
- Math Expression Nodes
  - Converts Python math expressions into Geometry, Shader, or Compositor node groups that can be edited and updated in place
- Node Layout
  - Sets node width, aligns selected nodes, and resets node locations
- Project Versioning
  - Quick shortcuts for saving numbered project files in an archive location
- Sequence Scene Link
  - Per-workspace option to lock the Sequence view to the globally active scene
- Strip Time
  - Sequencer sidebar panel and hotkeys for snapping strips to the playhead or timeline range and setting numeric start, end, and trim values
- Transfer to Scene
  - Adds move, copy, and link options to the Outliner context menu
- Update Images
  - Update all images from the node editor sidebar, automatically change settings based on file name patterns, and change file sources with text based find and replace
- Vertex Location Keyframes
  - Adds keyframes to objects using the vertex positions from a selected mesh
- Viewport Shading
  - Adds viewport shading options to the View menu along with number pad shortcuts



## Launch Mesh Kit — Geometry Editing

![3D render of an abstract M-shaped logo made up of blocks with some rounded corners in soft purple, text in the image reads Mesh Kit from the Mograph team at Launch by NTT DATA](images/MeshKit.jpg)

Extension documentation and bug reports — https://github.com/jeinselen/Blender-MeshKit

- Copy Paste
  - Stores geometry in a project-specific clipboard for easy copy/paste between mesh or curve objects
- Edit Attribute
  - Create and edit attributes for mesh and curve objects, including value gradients between specified positions
- Image Mesh
  - Import alpha images as mesh islands with automatic segmentation, and re-import with new settings while preserving material edits
- Mesh Align
  - Shift object geometry relative to origin based on bounding box
- Planar UV
  - Projects UV coordinates from a specified axis using numerical scale inputs for repeatability
- Point Array
  - Generates vertex point arrays in various patterns, including cubic grid, golden spiral, poisson packing, rectangle, triangle, hexagon, random walk, and QR code
- Radial Offset
  - Offsets vertices using radial coordinates, useful for increasing radial scales by a specified distance
- Segment Mesh
  - Breaks up large contiguous meshes into chunks, useful for partitioning maps for use in game engines
- UV Mesh
  - Bake selected UV map of an evaluated mesh into a new 2D mesh object
- Vertex Quantize
  - Snaps vertices to customisable XYZ steps



## Launch Render Kit — Rendering Management

![3D render of an abstract R-shaped logo made up of blocks with some rounded corners in soft reds and oranges, text in the image reads Render Kit from the Mograph team at Launch by NTT DATA](images/RenderKit.jpg)

Extension documentation and bug reports — https://github.com/jeinselen/Blender-RenderKit

- Render Variables
  - Adds dynamic variables to rendering output paths, including:
    - The name of the current project, scene, view layer, collection, camera, selected item, material, node, socket (for node rendering only), or closest timeline marker
    - The selected render engine, device, samples, features, and rendering duration (in total seconds or HH:MM:SS formats)
    - The current computer host, processor, platform, system type, OS version, Python version, and Blender version
    - Date, time, global serial number, current frame, and batch rendering index (see below batch feature)
    - Custom scene, render layer, and object data values that can be set using drivers or animation data
- Autosave Images
  - Automatically saves every render in a specified folder using custom name and formatting
- Autosave Videos
  - Automatically processes image sequences using FFmpeg after rendering completes, with the option to keep single-frame sequences as still images
- Render Batch
  - One-click rendering of collections, items, cameras, or texture folders to individual images or sequences
- Render Node
  - One-click baking of specific material nodes to texture files, including non-mesh items via a temporary meshing step
- Render Screenshot
  - Saves high-resolution images of selected nodes or entire node trees (Geometry, Material, and Compositing) by stitching multiple captures
- Render Settings Sync
  - Copies render, output, and Render Kit settings from the active scene to other selected scenes
- Render Proxy
  - Shortcut for triggering a proxy render with resolution and engine settings
- Render Region
  - Adds numerical inputs for the render region feature
- Render Data
  - Tracks the total time spent rendering a project and displays estimated time remaining during animation sequence rendering
- Render Notifications
  - Sends a push notification or local voice announcement (MacOS only) when renders complete

## Launch Render Remote

This is an _experimental_ feature for rendering over the local network and is not included as part of the official Render Kit due to inherent security concerns. Blender does not support encrypted storage of security keys (everything is stored as plain text) and the codebase is generated by non-experts in networking and security. Please use extreme caution. Extension documentation — https://github.com/jeinselen/Blender-RenderRemote



## Launch Delivery Kit — Quick Exports

![3D render of an abstract D-shaped logo made up of blocks with some rounded corners in soft yellow-oranges and purple, text in the image reads Delivery Kit from the Mograph team at Launch by NTT DATA](images/DeliveryKit.jpg)

Extension documentation and bug reports — https://github.com/jeinselen/Blender-DeliveryKit

- I/O formats:
  - CSV Data
    - Import `X, Y, Z` rows as mesh point positions or translation keyframes
    - Export mesh point positions or translation keyframes as `X, Y, Z` rows (with controls for channel assignments and positive/negative inversion)
  - Splinemaker ([NURBS based VR editing app](https://github.com/jeinselen/Godot-SplineMaker) for Quest 3 and Steam Frame)
    - Import Splinemaker JSON files as NURBS splines
    - Export NURBS splines as Splinemaker JSON files
  - SVG Curve
    - Import SVG vectors as curve objects (NURBS)
    - Export curve objects as SVG vectors (Bézier)
  - SVG Mesh
    - Import SVG files as meshes, each element offset on the Z axis to preserve layer sorting, and fill colour as mesh attribute (basic support only)
    - Export mesh silhouettes or UV maps as SVG vectors (silhouette calculated from specified axis or current view)
- Export presets (with dynamic naming and export location):
  - Unity 3D and Unreal Engine (FBX)
  - ThreeJS (GLB)
  - Godot (GLTF)
  - Element3D (OBJ)
  - Xcode (USDZ)
  - 3D Printing (STL)
  - Item Position (CSV)
  - Item Vertices (CSV)
  - SplineMaker (JSON)
- Curve translation between Bézier and NURBS (standalone operator that's used during conversion between SVG and Blender splines)



These extensions are a direct continuation of the original VF Tools add-ons by Vectorform for Blender 2.8 through 4.1, and maintain the original GPL licensing.

Software is provided as-is with no warranty or provision of suitability. These are internal tools and are shared because we want to support an open community. Bug reports are welcomed (please use the specific extension repository, not this centralised hub), but we cannot commit to fixing or adding features. Not all features may be actively maintained, as they're updated on an as-needed basis.
