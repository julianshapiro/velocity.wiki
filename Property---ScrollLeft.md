```diff
- NOTE: This documentation is for Velocity v2.
```

# Property: ScrollLeft

This is used to set the `scrollLeft` property on an element. Unlike other properties it currently only supports `px` and `%` units. Internally the `scrollLeft` property is a pixel value, so it will convert from a percentage if that is used.

Please note that the user may attempt to scroll the page while this is animating, so you may wish to put in extra handling to prevent user scrolling while the animation is running.

```javascript
element.velocity({
    scrollLeft: "50%"
});
```
