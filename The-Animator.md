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
Blends last two animations over a specified time (blendTime).
```
const animationTransforms = gltf.getAnimationTransforms(model, animation, blendTime);
```

## Applying animations
Applies the animation to the skin and sets the uniforms in your shader.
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