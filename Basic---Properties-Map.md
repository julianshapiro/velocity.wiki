```diff
- NOTE: This documentation is for Velocity v2.
```

# Basics: Properties Map
## Properties

Velocity auto-prefixes properties (e.g. transform becomes webkit-transform on WebKit browsers); do not prefix properties yourself.

Velocity animates any numeric values found. Hence, you can pass in:

```javascript
{ padding: "10px" }
```

or

```javascript
{ padding: "10px 5px 20px 5px" }
```

## Values 

Velocity supports the px, em, rem, %, deg, and vw/vh units. If you do not provide a unit, an appropriate one is automatically assigned if required - usually px, but deg in the case of rotateZ for example.

```javascript
$element.velocity({
    top: 50, // Defaults to the px unit type
    left: "50%",
    height: "*=2" // Double the current height
});
```
