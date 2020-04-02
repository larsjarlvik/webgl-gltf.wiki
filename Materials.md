## Accessing materials
```
const materialId = model.meshes[0].material;
const material = model.materials[materialId];
```

## Applying material
```
gl.activeTexture(gl.TEXTURE0);
gl.bindTexture(gl.TEXTURE_2D, material.baseColorTexture);
gl.uniform1i(uniform, 0);
```

See [Material](https://github.com/larsjarlvik/webgl-gltf/wiki/Model-structure#material) in model structure for available properties.