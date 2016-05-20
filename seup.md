# SceneExpress upon Puresoft3D
## Overview
[Puresoft3D](https://www.github.com/callmezhou/puresoft3d) is a software graphics pipeline project and S.E.U.P. is a simple scene rendering engine built on top of Puresoft3D. The first two purposes of S.E.U.P. are:

- To facilitate building and viewing more complex scenes which **makes the project less boring**.
- To help test the software pipeline with **more specially designed scenes**.

I will try to keep both the functional and structural design as simple and straightforward as possible, so as to finish the first version earlier. This is about the first version, not the final one above all.

## Module structure
S.E.U.P. consists of an editor and a static library.

User makes scene package by the editor. Application programme then loads scene package, manipulates scene content, and renders it with the APIs in the static library. The module hierarchical diagram is as below.

![module relationship diagram](https://3sb9dg.dm2302.livefilestore.com/y3mqAa4kcF9tUxm4TBLUBAzCElg3Ad79nmg-rDFsZP7bsZMN-ma0wGQA0luQc8Qgo9oHdsBE3QRmseAkdPzqIKXgjuRJcbmh1dBATFM1tC333ns54Gzz6UnhvnHMQnXnrIvGL-cJ03CD8fkfBQCzzTvOg?width=502&height=122&cropmode=none)
## Base scene structure
S.E.U.P.'s world is a bunch of **SceneNode** s. A scene has many **characters**, which in turn have many **componets**. but in S.E.U.P.'s notation, **all are SceneNode instances**. 

A **character** is a **SceneNode instance with** no mesh connected, but **only transformation** data, and **components** of a character are **SceneNode instances with both mesh and transformation**. For convenience, we call the character SceneNode the root node.

S.E.U.P. recommends that a **character node’s transformation** always **represents the world position of the whole character's geometery centre**. The editor always follows this rule, so it may create confusion if application gives it different meaning. Component nodes are desendent nodes of character having relative transformation. However, **‘character’ and ‘component’ are** not currently in S.E.U.P.'s notation, they are **concepts beard in user’s mind**.

S.E.U.P. does not limit the depth of a scene node tree. A charactor’s root node can be a desendent of another character's root node, but its transformation must be downgraded from absolute to relative.
## Editor functions
The S.E.U.P. editor is a scene package maker, not a common purpose CAD tool, so do not expect it to be 3D Max. But even if we try hard to limit its functionality, it is still enough complicate to cost long time to finish.

Functions for the first version are listed below.

- Load mesh from disk file.
- Edit component node.
 - Assign/Add mesh. *(add more L.O.D. meshes to one scene node)*
 - Assign textures.
 - Assign shader. *(different shader may require more/different textures)*
- Preview character node in character's local space.
- Edit character node in world space.
 - Rotate/scale character in local space and move it in world space.
- Bake light/shadow map.
- Create cube map (from user defined position).
- *Create mirror.*
- Assign post processing
 - Support: bloom, HDR.
- Save (and load) scene project package.
- Build scene binary package.
### Load mesh
- Only support Wavefront OBJ for now.
- Content of an OBJ file is regarded as one character.
- In an OBJ file, a new object sign 'o', new group sign 'g', or a new material-usage sign 'usemtl' defines an independent mesh and a component.
- Every recognized mesh is loaded as a sceneMesh instance and stored in a **mesh list**.
- Every recognized mesh creates a component sceneNode instance.
- A character sceneNode instance (the root node) is created for all new components from a mesh file. All root nodes are stored in a **character list**.
- Textures are loaded and stored in a **texture list**.
- To keep it simple, 'material' information is embedded in mesh instance, not separated. (Except for texture)

Sample OBJ file:

> sample1.obj  
o "object1"  
g "group1"  
usemtl "material1"  
f xx/xx/xx xx/xx/xx xx/xx/xx  
f xx/xx/xx xx/xx/xx xx/xx/xx  
f xx/xx/xx xx/xx/xx xx/xx/xx  
usemtl "material2"  
f xx/xx/xx xx/xx/xx xx/xx/xx  
f xx/xx/xx xx/xx/xx xx/xx/xx  
f xx/xx/xx xx/xx/xx xx/xx/xx  
g "group2"  
f xx/xx/xx xx/xx/xx xx/xx/xx  
f xx/xx/xx xx/xx/xx xx/xx/xx  
f xx/xx/xx xx/xx/xx xx/xx/xx  
o "object2"  
usemtl "material3"  
f xx/xx/xx xx/xx/xx xx/xx/xx  
f xx/xx/xx xx/xx/xx xx/xx/xx  
f xx/xx/xx xx/xx/xx xx/xx/xx  

The above file creates the following sceneNode instances,
|No.| Node name                  | Mesh | Role     |
|---|----------------------------|------|----------|
|1  | "object1/group1/material1" | 1    | Component|
|2  | "object1/group1/material2" | 2    | Component|
|3  | "object2/material3"        | 3    | Component|
|4  | "sample1.obj"              | none | Character|

and the following mesh instances.
|No.| Mesh name                  |
|---|----------------------------|
|1  | "object1/group1/material1" |
|2  | "object1/group1/material2" |
|3  | "object2/material3"        |
###Edit component node 
The main purpose of component editing mode is to let you assign proper shader programme to draw the mesh. The editor assumes OBJ files to be imported are maturely edited, so it does not have functions to edit relative-position, direction, and shape of a character and its components. To modify those, you have to turn to your CAD programme.