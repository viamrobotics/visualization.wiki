Dec 9, 2026 · @Micheal Parks

Since 3.0, the Viam visualizer - also known as the 3D Scene tab in [app.viam.com](https://app.viam.com) - has introduced a lot of features with the intent of making it easier to work with robots that move. You can now drag an arm's target and see its inverse kinematics solution as you go, export your scene as a URDF, and create and edit several obstacles at once in build mode.

This post covers important features shipped from 3.0 through 4.3

## Higher fidelity scenes

<p align='center'>
<img width='50%' alt="Screenshot 2026-12-07 at 14 27 03" src="https://github.com/user-attachments/assets/35911d5b-d0a7-4a09-b6c7-1cf2002792f1" />
</p>

- **WebGPU rendering.** The scene now renders with WebGPU and falls back to WebGL2 in browsers that don't support it yet. The swap to this technology was to further invest in rendering more complex scenes with higher fidelity. The scene also now stops redrawing when nothing has changed, such as when polled poses are the same, when we can determine that objects are static, or when an object is just sitting selected.
- **Ambient occlusion.** Realistic mode now adds soft contact shadows to opaque and translucent geometry, so parts read as solid and their spacing is easier to judge. You can turn it off or adjust its strength in settings.
- **Geometry opacity.** A new setting controls how see-through colliders and other translucent geometry are.
- **Cylinders.** Cylinder geometry draws everywhere it can appear: frame configs, kinematic models, and motion plans. On viam-server v1.18 or newer, you can also pick it in the frame and obstacle editors.
- **DH arms.** Arms defined with DH kinematics now draw their links, move previews, and saved poses.

## Moving arms

Move mode got the most work in this cycle.

<p align='center'>
<img alt="arm" width='50%' src="https://github.com/user-attachments/assets/cf905b45-9d53-4db8-961a-646c9c4dd5c5" />
</p>

- **Live IK ghost.** While you drag the move gizmo, a ghost of the arm follows along and shows the IK solution in real time. This also works for frames the arm carries, such as a gripper or tool tip.
- **Reach and travel in the scene.** Labels next to the target show how far the move travels and whether IK can reach the pose, so you know before you plan.
- **Plan as you go.** Move and Preview are now one panel. When the target stops moving, the visualizer plans the move for you. Previews open on their final frame.
- **Save poses.** Save an arm's current pose from Move mode, and it's stored as an arm-position-saver. Saved poses show up in a Saved poses folder in the world tree, where you can send the arm back to one or delete it.
- **Stop button.** Stop halts the arm during Move, Execute plan, and Move to pose.
- **Smoother live poses.** Arm and gantry frames now follow joint readings directly instead of polling `getPose` for each frame, so live motion uses much less bandwidth and all links move in unison.

## Editing scenes

<p align='center'>
<img width='50%' alt="edit" src="https://github.com/user-attachments/assets/12925036-38c2-410d-bf02-c3b8f51d3af0" />
</p>

- **Multi-select editing.** Select several objects and you get one details panel. Values they share appear as normal, and values that differ show as a dash. The transform gizmo moves, rotates, and scales the whole selection at once.
- **Duplicate and delete.** Press Shift+D in build mode, or use the details panel, to duplicate obstacles and Complex obstacle shapes. You can delete obstacles and frames from their details panel too.
- **Complex obstacles.** Edit the offset and geometry of several shapes in one Complex obstacle together, and delete them together.
- **Folder visibility.** Each world tree folder has a toggle that hides everything inside it.

## Files

<p align='center'>
<img width='50%' alt="Screenshot 2026-12-08 at 14 12 53" src="https://github.com/user-attachments/assets/3c16fd9d-a30e-4222-bc12-d55e65f4b1f8" />
</p>

- **File menu.** A new File button opens files and folders and runs scene exports from one place.
- **URDF import.** Drop a URDF file or a robot description folder onto the scene and it draws there, with every joint at zero. Meshes the URDF references are loaded along with it.
- **Mesh import.** Drop in or open standalone STL, GLB, and glTF files. A dropped folder without a URDF loads each supported file it contains.
- **URDF and MJCF export.** Export the current scene as URDF or MJCF from the File menu, ready for simulators and other robotics tools.

## Replaying motion plans from Viam data

In the local visualizer, motion plan replayer can now import plans captured to Viam data, so you can step through a plan your machine ran without exporting it by hand like you can in app.viam.com. While a plan is showing, the replayer hides the live machine's world tree folders and lists the plan in its own Motion plan folder. That way the scene shows only the plan. 

## Desktop and local app

- **Viam login.** Sign in with your Viam account to pick machines in the local visualizer.
- **Background updates.** On Windows (installer build) and Linux (AppImage and .deb), the desktop app downloads updates in the background and installs them when you quit. MacOS updates are coming soon!
- **Zero-config draw server.** The desktop app's draw server listens on `:3030` when that port is free, so `client/api` scripts reach it without any setup.

## For developers embedding the visualizer

Version 4.0 made `<Visualizer />` much easier to embed in your own Svelte app.

- **`<Arm />`** draws a single arm live in its own base frame. Use it with `useCamera().fit()` to frame the arm once it's ready.
- **Per-plugin imports.** Each plugin has its own subpath, such as `@viamrobotics/visualization/plugins/measure-tool`, so you load only what you use.
- **`<Machine>`** now owns the machine connection. Plugins that don't need a machine work without one.
- **Independent state.** Each `<Visualizer>` keeps its own state, and you can pass `storageKey` to persist it.
