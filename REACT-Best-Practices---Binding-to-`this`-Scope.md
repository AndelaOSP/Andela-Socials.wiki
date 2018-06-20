

# **Use .bind() in best way**
There are two ways of binding the custom component’s `this` scope.
1. Binding them in constructor.(Do this)

![image](https://lh5.googleusercontent.com/hUyxF9d1J4XJW6CsgupDMR96oxl4dikeEU1fYKxRr9GWhgaeeMcMEPgNxsvQQ4We4fk6Vspkmzgu8eYwHjlmkICRWRVbOWKXvxTQLn7IIo5W57-DzGeYL3ylg-9qDPy05Ae2FLEM)

With this way only one extra function is created at the time of component creation, and that function is used even when render is executed again.

2. Binding at the time of passing as prop value (Avoid this).

![image](https://lh3.googleusercontent.com/aHDdiOzVfCRAw0ckEzYiRYs7XjKPDhEa7dROHMqMn4_gGjVs9Ee1VreEYvGu8EMDrJX4WhsAtDoS5P703znxuQkAjCsi77e9AXpJLii9kUiwDJrFpqg8ejbHwb3Ufyjbk9US-wml)

`.bind()` method creates a new function each time it is run, this method would lead to a new function being created every time when the render function executes. This has performance implications. In small applications we cannot notice them, however, in large applications we can notice them.

Solution:
* It's better to bind your custom functions in constructor.
* There is a Babel plugin called [Class properties transform](https://babeljs.io/docs/en/babel-plugin-transform-class-properties/). You can write auto-bound function using the fat-arrow syntax.

![image](https://lh6.googleusercontent.com/Ujzg24my-EQY913mSVzDWFh5mUyaxHfNrzQZ4EKpe6tqiJlaVJx7MAdJFgVbMN5VzdSGuaPhTmt8p5WLhyVQpoXu5MzF4fubykCT17EqHFxHuUykQeWMEv6mBC8mWkAXN2nyBzwb)

If we see the above code there are no functions to bind.
