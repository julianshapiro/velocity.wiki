```diff
- NOTE: This documentation is for Velocity v2.
```

# Command - Style

The `"style"` command allows you to set or get a property on an element while maintaining Velocity's internal cache.

```javascript
element.velocity("style", "opacity", 0.5);
element.velocity("style", { opacity: 0.5, height: "10em" });
```
