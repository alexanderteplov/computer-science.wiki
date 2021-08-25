# V8 hidden classes

The V8 engine has this optimization feature.

To more efficient work with classes dynamic properties V8 creates intermediate classes: every time you add a new property in run time V8 cashes a new (hidden) class and the reference to it (if there isn't already such cashed sample).

So, if you add the same properties in a different order - there will be different classes in a cache chain. This affects performance.

## *Links*

- [How JavaScript works: inside the V8 engine + 5 tips on how to write optimized code](https://blog.sessionstack.com/how-javascript-works-inside-the-v8-engine-5-tips-on-how-to-write-optimized-code-ac089e62b12e)
