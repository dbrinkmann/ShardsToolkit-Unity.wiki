## Quick start: a simple object with collision

This walks one model (a crate, say) from Unity to a solid object in game. The example uses a mod and library both named `my-mod`; use your own name everywhere you see it.

1. **Set up the toolkit (once).** Open this project in Unity 2022.3.62f3. Run **LoA Toolkit → Create Mod**, then open **LoA Toolkit → Build Mod Package** and set **Base Path** (your server's `aria` folder), **Mods Path** (your server's `mods` folder) and **Current Mod** (`my-mod`).
2. **Create the library (once).** In the Project window, select the folder you want it in. Run **LoA Toolkit → Custom Assets → Create New Custom Object Library**. Select the new prefab and set **BundleName** to `my-mod`.
3. **Import your model.** Drag the `.fbx` (or an existing prefab) into your Assets folder.
4. **Make it a client object.** Run **LoA Toolkit → Custom Assets → Create New Client Object** and fill in:
   - **Source Model**: your model
   - **Object Name**: e.g. `MyCrate`
   - **Add Box Collider**: leave it ticked
   - **Add To Library**: your library prefab

   Click **Create Client Object**. The dialog tells you its slot, e.g. client id 1. Write it down.
5. **Check the collider.** Open the new prefab. It has a child object called `Collider` with a box fitted around the whole model. Select it and adjust **Center** and **Size** if the box is too big (for example, it includes a thin decoration players should walk past). Leave the child's name as `Collider` and don't move the component to the root.
6. **Build.** In **Build Mod Package**, add your library under **Custom Object Libraries** and click **Build Mod Package**.
7. **Confirm the collision was exported.** Open `<Mods Path>/my-mod/assetbundles/my-mod/ObjectCollisionData.xml`. It should contain an `ObjectTag` with your `ClientId` and at least one `CollisionBounds` line. No entry means no collision in game.
8. **Write a server template.** Create `<Mods Path>/my-mod/templates/my_crate.xml`:

   ```xml
   <?xml version="1.0" encoding="utf-8"?>
   <ObjectTemplate>
     <Name>Crate</Name>
     <ClientId>1</ClientId>
     <CustomAssetBundle>my-mod</CustomAssetBundle>
   </ObjectTemplate>
   ```

   `ClientId` is the slot from step 4; `CustomAssetBundle` is your library's BundleName.
9. **Serve the bundle and restart.** Point your cluster config at the built bundle (see [Iterating On A Mod](https://github.com/dbrinkmann/ShardsToolkit-Unity#iterating-on-a-mod)) and restart the server so it reads the new collision file.
10. **Test it.** Log in with a staff account, type `/create my_crate` and target the ground. Walk into the crate: you should stop at the box you set in step 5.

Any object created from that template gets the collision automatically; you don't add anything else to the template.

## Placing objects in a map

**An object in your map only has collision if it is an instance of a client object prefab from your object library.** The server never sees your scene's meshes or Unity colliders. When you build, the toolkit lists every client object prefab instance in the scene in `PermanentObjects.xml`, with its `ClientId`, position, rotation, scale and library. The server then gives each one the collision boxes recorded for that `ClientId` in `ObjectCollisionData.xml`.

1. Make the object a client object in your library first (quick start steps 2–5).
2. Drag **the prefab** from the Project window into your scene. Don't drag in the `.fbx` or a copy of its mesh.
3. Move, rotate and scale it as you like. The collision follows the instance.
4. Build with the scene under **Mod Scenes** and the library under **Custom Object Libraries**.
5. Open `<Mods Path>/my-mod/mapdata/<SceneName>/PermanentObjects.xml` and check there is a `StaticObject` line for each placed object. Each line starts with the object's `ClientId` and ends with your library name.
6. Restart the server.

What gets collision in game:

| In your scene | Collision in game? | Why |
| --- | --- | --- |
| An instance of a prefab in your library | Yes | It's exported with its `ClientId` |
| A model, `.fbx` or mesh dragged in directly, even with a mesh collider | No | It isn't a client object, so the server never hears about it. Players see it and walk through it |
| An unpacked prefab instance (**Unpack Prefab**) | No | It's lost its link to the prefab, so the build skips it and logs `ClientObject with no Prefab!` in the Console |
| A client object prefab that isn't in a library | No | The build only sets `ClientId` on library prefabs, so it keeps 0 (or an old id) |
| An instance whose `Collider` boxes you edited in the scene | Uses the prefab's boxes, not your edits | The server looks boxes up by `ClientId`. Edit the prefab itself, then rebuild |
| An instance under a rotated or scaled parent | Wrong place or size | The export uses the object's world position but its local rotation and scale. Group objects under parents with no rotation and a scale of 1 |

For terrain and ground that isn't a client object, paint collision with **LoA Toolkit → Dynamic Editors → Collision Editor** instead.

## How collision works

The server, not the client, decides what blocks movement, and it reads that from `ObjectCollisionData.xml`. The toolkit writes that file when you build your object library, from **box colliders on child objects named exactly `Collider`**. A collider anywhere else, including on the prefab root, is silently ignored: the object looks fine in game but players walk through it.

Three child names are exported:

| Child name | Written as | What the server uses it for |
| --- | --- | --- |
| `Collider` | `CollisionBounds` | Blocks movement and pathing |
| `ObjectBounds` | `ObjectBounds` | The object's footprint, read by scripts through `GetObjectBounds` (housing and plot placement checks) |
| `RoofBounds` | `RoofBounds` | The roof area, read by housing scripts through `GetTemplateRoofBounds` |

Collision XML is server data. It lives in your server mod folder and is never part of the Steam Workshop package.

## Shaping collision for complex objects

One box is enough for a crate. For anything with an opening or an irregular outline, use several boxes so players can walk where they should.

1. Open the prefab and select the existing `Collider` child.
2. Duplicate it (Ctrl+D) once per extra box. Each copy must keep the name `Collider` exactly; Unity's default `Collider (1)` is ignored. Rename every copy.
3. Position and size each box. A gateway, for example, is two boxes for the pillars and one for the lintel above head height.
4. Keep every `Collider` a direct child of the prefab root. A nested one is still exported, but its position is measured from its own parent, so it lands in the wrong place if that parent is offset.
5. Rebuild and check that `ObjectCollisionData.xml` lists one `CollisionBounds` line per box.

Rules that catch people out:

- **Box colliders only.** Mesh, sphere and capsule colliders are not exported, even on a child named `Collider`.
- **`ObjectBounds` and `RoofBounds` must be direct children** of the prefab root, each with a box collider.
- **Creatures are skipped.** A prefab with a `Mobile` component never gets static collision; creatures collide through their template's `BodyOffset`.
- **Slot 0 is reserved.** Your first object is client id 1, and ids follow the object's position in the library. Reordering the library changes ids, so update your templates if you do.

## Changing collision later

Collision is server data, so changing a box needs a server restart, not just a new client bundle.

1. Edit the `Collider` boxes in the prefab.
2. Click **Build Mod Package** again. This rewrites `ObjectCollisionData.xml` and bumps the bundle version.
3. Restart the server so it reloads the collision file.
4. Relaunch the client if the mesh changed too. With local bundles it picks up the new version automatically.

If you publish to Steam Workshop, remember the collision XML is not in the package. Copy `<Mods Path>/my-mod/assetbundles/` to every server that runs your mod.

Scripts can also change an object's collision at runtime: `obj:SetCollisionBoundsFromTemplate("my_crate")` copies another template's boxes, and `obj:ClearCollisionBounds()` removes them (for example, an opened gate).

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| An object in my map has no collision, but the same object made with `/create` does | It was placed as a model or an unpacked prefab, not a library prefab instance | Replace it with an instance of the prefab; see [Placing objects in a map](#placing-objects-in-a-map) |
| Players walk straight through the object | Collider is on the root, renamed (`Collider (1)`), or isn't a box | Move it to a direct child named exactly `Collider` with a `BoxCollider`, rebuild |
| No entry for the object in `ObjectCollisionData.xml` | Same as above, or the prefab has a `Mobile` component | Fix the collider; creatures use `BodyOffset` instead |
| XML is right but no collision in game | Server not restarted, or the mod isn't in the cluster config | Restart; check the `Mod` entry lists your bundle |
| Collision is on a different object | Template `ClientId` doesn't match the library slot (library was reordered) | Check the slot in the library and update the template |
| Collision is right but the wrong model shows | `CustomAssetBundle` doesn't match `BundleName` | Use the exact BundleName in the template |
| Collision box is in the wrong place | `Collider` is nested under an offset child, or the model's pivot is offset from its mesh | Make it a direct child of the root; line its Center up with the mesh |
| Build fails: "contains a prefab without a ClientObject component at index N" | A prefab was dragged into the library by hand | Add a `ClientObject`, or recreate it with **Create New Client Object** |
