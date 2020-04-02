## Root
```
{
    name: string,
    animations: {
        name: channel[]
        ...
    },
    materials: material[],
    nodes: node[],
    meshes: mesh[],
    skins: skin[],
    rootNode: number
}
```

## channel
List of keyframes for each animation
```
{
    translation: KeyFrame,
    rotation: KeyFrame,
    scale: KeyFrame,
}
```

## keyFrame
Transform executed at specific time.
```
{
    time: number;
    transform: vec3 | quat;
    type: string ('translation' | 'rotation; | 'scale');
}
```

## material
Textures and material info for PBR.
```
{
    baseColorTexture: WebGLTexture | null;
    roughnessTexture: WebGLTexture | null;
    emissiveTexture: WebGLTexture | null;
    normalTexture: WebGLTexture | null;
    occlusionTexture: WebGLTexture | null;
    baseColor: vec4;
    roughnessMetallic: vec2;
}
```

## node
Model node hiearchy with animation transforms and reference to mesh + skin
```
{
    id: number;
    name: string;
    children: number[];
    localBindTransform: mat4;
    skin?: number;
    mesh?: number;
}
```

## mesh
Mesh buffers the mesh and connected material 
```
{
    elements: number;
    indices: WebGLBuffer;
    positions: GLBuffer;
    normals: GLBuffer | null;
    tangents: GLBuffer | null;
    texCoord: GLBuffer | null;
    joints: GLBuffer | null;
    weights: GLBuffer | null;
    material: number;
}
```

## skin
Skinning information with the inversed bind transform and affected joints
```
{
    joints: number[];
    inverseBindTransforms: mat4[];
}
```