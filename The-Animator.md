## Set animation
Start animation
```
gltf.pushAnimation(model.name, 'Walk');
```

## Get animations
Gets the two latest animations for blending.
```
const animation = gltf.getActiveAnimations(model);
```

## Blending animations
Blends two animations, blendTime is how long the blend should take.
```
const animationTransforms = gltf.getAnimationTransforms(model,
    animation.current, animation.currentDuration,
    animation.previous, animation.previousDuration,
    blendTime
);
```

## Applying animations
```
gltf.applyToSkin(model, animationTransforms).forEach((anim, i) => {
    gl.uniformMatrix4fv(uniforms.jointTransform[i], false, anim);
});
```

## Advancing animation
Advances an animation in milliseconds.
```
gltf.advanceAnimation(performance.now() - lastFrame);
```