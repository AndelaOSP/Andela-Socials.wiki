
# **Avoid using setState and component lifecycle hooks with Redux:**
Manage the application state using redux store when it is in global state. Avoid using setState in your component when you are using state management libraries like redux. Use component state when it makes sense ie. A Button component that shows a tooltip when hovered would not use Redux.

Avoid Doing this.

![image](https://lh3.googleusercontent.com/SMKOPQy1nVRLMDpo0Aomq0w4YcTTX2s9JydmUkA60BffDk0bQVtIJuD6k2RoL49bSWjLaaAIzeJN_WkvUuCfAn510x9obdriwVgQ5VvD-T6B-UzNUB4aejRRfF7IdtlkBiU8hH9u)

Instead do this

![image](https://lh3.googleusercontent.com/EorwQjoxpFu9jRgAHrOGD1FaVDpei7CJEJZsI5m97fYOJUVDxqE7GXpNrs0koSH__jH3hnDZit4CVhOw5uaV6p1b645Wte4SoPDjjZ22Gc1nmKvfl8v2fvfrTK273S4ZtK6sHuoY)

Here we used the redux store to get state and render it in the view directly. There is no need of using setState and component lifecycle hooks again. Redux is there to do the state management job for you.