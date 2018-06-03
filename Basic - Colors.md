```diff
- NOTE: This documentation is for Velocity v2.
```

# Feature: Colors 

Internally Velocity will convert all colors to their `rgb` / `rgba` values before using. It supports all web color names, and can convert between types. This allows you to use things such as `rgba(red, 0.5)` and have it convert automatically, this also allows animation from one color value to another.

```javascript
$element.velocity({
    backgroundColor: [ "rgba(red, 0.5)", "rgba(green, 0.25)" ]
});
```
