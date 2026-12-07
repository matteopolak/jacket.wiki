# Extensions/Gltf

> **API reference:** [Extensions/Gltf on the docs site](https://jacket.matteopolak.com/api/Extensions/Gltf) has every declaration with its signature, examples and source link.

Loads, validates and writes glTF 2.0 assets (JSON text or binary GLB) within explicit limits. Nothing
here touches the file system or network: external buffers and images come from a `Gltf_Resolver`
you supply. Closed sets in the document are enums, such as
`asset.document.accessors[0].component_type == .FLOAT` and `.type == .VEC3`.

```jai
#import "Extensions/Gltf";

asset, error := gltf_load("{\"asset\":{\"version\":\"2.0\"}}");
assert(error.kind == .NONE);
defer gltf_free(*asset);
assert(asset.document.asset.version == "2.0");
```

## Import

```jai
#import "Extensions/Gltf";
```

## Types

| Name | Summary |
| --- | --- |
| `Gltf_Accessor` | A typed view onto a buffer view: `count` elements of `type` made of `component_type`, with optional `min` and `max` bounds and a `sparse` override. |
| `Gltf_Accessor_Type` | How many components make one accessor element: a scalar, a vector of 2 to 4, or a 2x2 to 4x4 matrix. |
| `Gltf_Alpha_Mode` | How a material's alpha is interpreted: ignored, thresholded by `alpha_cutoff`, or blended. |
| `Gltf_Animation` | Keyframed motion: `channels` that connect `samplers` to node properties. |
| `Gltf_Animation_Sampler` | Keyframes: the accessor of times (`input`), the accessor of values (`output`) and the `interpolation` between them. |
| `Gltf_Animation_Target` | The node and property (`path`) an animation channel writes. |
| `Gltf_Anisotropy` | KHR_materials_anisotropy: highlights stretched along a direction, as on brushed metal. |
| `Gltf_Asset` | A loaded asset: the decoded `document` plus the bytes of each of its buffers, in the document's order. |
| `Gltf_Buffer` | A block of binary data: `byte_length` bytes, from `uri` or from the GLB binary chunk when `uri` is empty. |
| `Gltf_Buffer_View` | A byte range of a `Gltf_Buffer`, optionally strided and tagged with its GPU `target`. |
| `Gltf_Camera` | A camera, with the projection for its `type` filled in. |
| `Gltf_Camera_Type` | Whether a camera is a `Gltf_Perspective` or a `Gltf_Orthographic` projection. |
| `Gltf_Channel` | Connects the animation sampler at index `sampler` to the property in `target`. |
| `Gltf_Clearcoat` | KHR_materials_clearcoat: a glossy layer over the base material, with its own roughness and normal map. |
| `Gltf_Component` | The type of an accessor's components, with the glTF numeric codes. |
| `Gltf_Cursor` | A position in an accessor's elements, for `gltf_next_floats` and `gltf_next_index`. |
| `Gltf_Document` | The glTF root object: every array of scene data, which refer to each other by index. |
| `Gltf_Emissive_Strength` | KHR_materials_emissive_strength: scales `emissive_factor` beyond 1. |
| `Gltf_Error` | The outcome of a glTF operation; `kind` is `.NONE` on success. |
| `Gltf_Error_Kind` | Which stage of loading or validating failed. |
| `Gltf_Filter` | A sampler's texture filtering mode, with the glTF numeric codes. |
| `Gltf_Image` | Image data from a `uri` or from a buffer view, in which case `mime_type` must be `image/png` or `image/jpeg`. |
| `Gltf_Interpolation` | How an animation sampler blends between keyframes. |
| `Gltf_Ior` | KHR_materials_ior: the index of refraction of a dielectric surface. |
| `Gltf_Iridescence` | KHR_materials_iridescence: a thin film that shifts colour with the viewing angle. |
| `Gltf_Light` | One light of KHR_lights_punctual. |
| `Gltf_Light_Spot` | The cone of a spot light, in radians. |
| `Gltf_Light_Type` | The kind of a KHR_lights_punctual light. |
| `Gltf_Lights` | KHR_lights_punctual on the document: the list of lights that nodes refer to by index. |
| `Gltf_Material` | How a surface looks: PBR parameters, normal, occlusion and emissive inputs, and alpha handling. |
| `Gltf_Mesh` | A list of primitives drawn together, with optional default morph target `weights`. |
| `Gltf_Metadata` | The `asset` object: the glTF `version` the file targets plus optional authoring details. |
| `Gltf_Mode` | How a primitive's vertices are assembled into shapes. |
| `Gltf_Node` | A node in the scene hierarchy: it may place a mesh, skin or camera and has either a `matrix` or translation, rotation and scale. |
| `Gltf_Node_Light` | KHR_lights_punctual on a node: the index of the light it carries, into `Gltf_Lights`. |
| `Gltf_Options` | Limits that keep hostile input bounded; each is checked while loading. |
| `Gltf_Orthographic` | An orthographic projection with half-widths `xmag` and `ymag`. |
| `Gltf_Path` | Which property of a node an animation channel drives. |
| `Gltf_Pbr` | The metallic-roughness parameters of a `Gltf_Material`: base color, metalness and roughness, with their textures. |
| `Gltf_Perspective` | A perspective projection; a missing `zfar` means an infinite far plane. |
| `Gltf_Primitive` | One draw call of a mesh: vertex `attributes` by name (such as `POSITION`) to accessor index, optional `indices` and `material`, the assembly `mode`, and morph `targets`. |
| `Gltf_Resolve` | Resolver results are owned allocations, including on failure. |
| `Gltf_Resolver` | Fetches the external buffers and images of a document for `gltf_load`. |
| `Gltf_Sampler` | How a texture is filtered and wrapped. |
| `Gltf_Scene` | A set of root nodes, by index into `nodes`. |
| `Gltf_Sheen` | KHR_materials_sheen: a fabric-like layer of fuzz on the surface. |
| `Gltf_Skin` | The joints that deform a mesh: the joint node indices, the optional `skeleton` root and inverse bind matrices accessor. |
| `Gltf_Sparse` | An accessor's sparse storage: `count` replaced elements, their `indices` and new `values`. |
| `Gltf_Sparse_Indices` | The positions replaced by a `Gltf_Sparse` accessor, read from a buffer view. |
| `Gltf_Sparse_Values` | The replacement elements of a `Gltf_Sparse` accessor, read from a buffer view. |
| `Gltf_Specular` | KHR_materials_specular: the strength and tint of the specular reflection of a dielectric. |
| `Gltf_Target` | The GPU buffer a buffer view is meant for: vertex attributes or indices. |
| `Gltf_Texture` | A sampler and an image `source`, by index. |
| `Gltf_Texture_Info` | A texture reference from a material: the texture `index`, the UV set `tex_coord`, and the `scale` (normal) or `strength` (occlusion) that applies. |
| `Gltf_Texture_Transform` | KHR_texture_transform: moves, rotates and scales the UVs of one texture reference. |
| `Gltf_Transmission` | KHR_materials_transmission: how much light passes through a surface, with an optional texture. |
| `Gltf_Unlit` | KHR_materials_unlit: the material ignores lighting and shows its base colour. |
| `Gltf_Volume` | KHR_materials_volume: the thickness of a transmissive surface and how light fades inside it. |
| `Gltf_Wrap` | A sampler's texture wrapping mode, with the glTF numeric codes. |

## Procedures

| Name | Summary |
| --- | --- |
| `gltf_accessor` | Start allocation-free iteration over an asset from gltf_load or gltf_validate. |
| `gltf_decompose` | Splits an affine matrix, such as a node's world matrix, into translation, rotation and scale, the parts a node's `translation`, `rotation` and `scale` hold. |
| `gltf_error_free` | Release an error's owned strings. |
| `gltf_extension` | Decode one named extension object, such as `KHR_materials_ior`, from the `extensions` of a document, node, material or texture reference into a typed struct. |
| `gltf_free` | Release a loaded asset. |
| `gltf_load` | Decode text or GLB bytes and validate before returning. |
| `gltf_local_resolve` | Pass the asset's folder as user data, pointing to a string. |
| `gltf_next_floats` | Read the next vector or matrix (column-major); use cursor.components lanes. |
| `gltf_next_index` | Read an unsigned SCALAR without float rounding. |
| `gltf_node_local` | A node's transform relative to its parent, as a `Mat4` from `Extensions/Linear`. |
| `gltf_node_trs` | A node's translation, rotation and scale, the parts of `gltf_node_local`: the node's own `translation`, `rotation` and `scale`, with absent ones as zero, no... |
| `gltf_node_world` | A node's transform in the scene: its local matrix after those of its ancestors, root first. |
| `gltf_remove_extension` | Remove the extension `name` from the `extensions` of a document, node, material or texture reference of `asset`: the undo of `gltf_set_extension`. |
| `gltf_remove_extensions` | `gltf_remove_extension` for many objects: removes `name` from each of `extensions` that has it and returns how many did. |
| `gltf_set_extension` | Store a typed extension in the `extensions` of a document, node, material or texture reference, replacing the extension of that name: the write-back of... |
| `gltf_unpack_floats` | Read a whole accessor into a flat array of `count * components` floats, element after element (matrices column-major). |
| `gltf_unpack_matrices` | Read a whole MAT2, MAT3 or MAT4 accessor into an array of `Mat2`, `Mat3` or `Mat4` from `Extensions/Linear`, such as a skin's inverse bind matrices. glTF stores matrices by column, the order the... |
| `gltf_unpack_vectors` | Read a whole VEC2, VEC3 or VEC4 accessor into an array of `Vec2`, `Vec3` or `Vec4` from `Extensions/Linear`, such as positions, normals or texture coordinates. |
| `gltf_use_extension` | Add `name` to the `extensionsUsed` of an asset unless it is there. |
| `gltf_validate` | Check core references, layouts and hierarchy. |
| `gltf_world_matrices` | The world matrices of every node, indexed like `asset.document.nodes`. |
| `gltf_write` | Encode an asset as self-contained buffer JSON or GLB; image URIs remain unchanged. . |

---

Generated from [`stdlib/Extensions/Gltf/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Gltf/module.jai) and its doc comments. Fix the source, not this page.
