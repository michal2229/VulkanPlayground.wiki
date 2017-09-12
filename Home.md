## VulkanPlayground wiki

### ROADMAP - DONE
* setup build system
* make minor changes in chosen scene (instancing -> instancing-229)
* changing way of generating rings
* changing shaders behavior - point light instead of inf light
* making simple animation - moving light
* adding models (sun model, cage construct)
* enabling MSAA
* fixing text overlay with MSAA enabled
* making new scene (static baked scene)
* using many samplers for various material properties
* baking textures (UV'd and envmaps) in blender
* using normalmap and reflection from envmap

### ROADMAP - TODO
* make offscreen rendering
* use offscreen rendered image to make some effect (shadow, glow, etc.)
* use shadowing based on depth rendered from light's POV
* use other shader stages
* make use of model matrix for every 3D entity
* use more of PBR rendering, correct rendering equation
* divide frustum into many tiles with different detail
* use heightmap
* use bump mapping
* use parallax mapping
* use refraction
* use parallax-corrected reflection mapping
* use light probes to compute envmaps, diffuse maps etc. for PBR
* use correct light response curve
* use HDR envmap
* encapsulate rendering process to make it modular
* scene generation from JSON file, which describes shaders, materials, textures, models and their relations
* interactivity
    * getting info about what object was clicked, 
    * highlighting this object, 
    * making some action on click, 
    * defining objects behavior in config file (potentially dangerous),
    * marking ray intersection with object and click ray
* scene editor
* physics sim on compute shader
* AI programming
* simple engine development
* simple scripting
* simple 3D game