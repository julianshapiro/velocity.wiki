```diff
- NOTE: This documentation is for Velocity v2.
```

# Option - FPS Limit

This is a global option only, set via `Velocity.defaults.fpsLimit`. This allows you to change the maximum number of times a second that Velocity will update animations.

It must be set to a factor of 60, and by default it is 60. It is possible to set it higher although browsers may not actually respect that. Values of 15 or 30 will be the most use to mobile devices.

```javascript
Velocity.defaults.fpsLimit = 30; // Half the FPS
```
