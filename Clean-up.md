Pass the model to the dispose method, this will call the GL delete function for all buffers and any textures for all meshes in the model.
```
gltf.dispose(gl, model);
```