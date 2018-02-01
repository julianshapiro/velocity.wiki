```diff
- NOTE: This documentation is for Velocity v2.
```

# Option: Duration

Velocity supports durations specified in milliseconds as well as named durations: "slow", "normal", and "fast".

```javascript
element.velocity({ opacity: 1 }, { duration: 1000 });
```
or
```javascript
element.velocity({ opacity: 1 }, { duration: "slow" });
```
