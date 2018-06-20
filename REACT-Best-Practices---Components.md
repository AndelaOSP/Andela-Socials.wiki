# **Components**

A React component is basically any part of your UI. When designing components, always divide the UI into logical chunks. Each of these UI chunks are potential components.

**1. Break The UI Into A Component Hierarchy:**

Typically a single view of a user interface (e.g., the tree or trunk) is divided into logical chunks (e.g., branches). The tree becomes the starting component (e.g., a layout component) and then each chunk in the UI will become a sub-component that can be further divided into sub-components (i.e., sub-branches). This not only keeps our UI organized but it also allows data and state changes to logically flow from the tree to the branches, and then the sub branches.
![Break down component](https://lh5.googleusercontent.com/60rlPPpfoN1nNQF4FHWAnqKvOPVAB2ODChdQSstHi4OIs6-QRikSlpMsgQA02PiN5xQClbDeWB7VQscZwI-k3XqrYRYOsdUSwHa4_QRAoT9gJPcD73oZapkywzthDVKaOyVm3Qdh)


**2. Choosing the right Components:**

_Functional Component:_ Use a functional component if your component doesn’t do much more than rendering props. One way to think of these are as pure functions, because they will always render and behave the same, given the same props. Also, they don’t care about life-cycle methods and/as they are are Stateless Components.

example:

![functional component](https://lh6.googleusercontent.com/R3tscQoksNw8d48U3V-FNzrTB4ssT91QLkbgl0o5Uq0MDw1ogI6Pzav7sq3P_6EI_gYD4Rw4nOWHv05sguf-hDiKhvUUrJOpSvIQLo2QYoqEd8PQTUF5jmvKsWOBJHF2vE13DL8O)

_Class Based component:_ If a component needs internal state and component life-cycle methods then go for a class based component.
example:

![class based component example](https://lh4.googleusercontent.com/A6-sjQVxj9s-sTQXVItqKFecOa4I-H2qtQQIEpCwU_7A4DPwHqTkD3NSLSy7GX7bYWzhwp7rkLbJbdjlgI0cXK6nKQKAHMSSupzhMjuOgNU1O4mmJWnF3kZrYHSweAe7RydhQjB7)

**3. Differentiate Presentational Components and Container Components.**
When we are architecting a react application with redux, we should split our components into presentational and container components.
Presentational components are components that render HTML. All our presentational components are stateless components, so are written as functional stateless components unless they need state and lifecycle hooks. Presentational components will not interact with redux store for state. They receive data via props and render it.
Container components are for getting data from redux store and providing the data to the presentational components. They tend to be stateful.

![Presentational and Container components](https://lh5.googleusercontent.com/Kf4-51q9ZOXzbLrlVCXL47aACciOKuYN6kY0eciHU2aQfk29wHTIxR1iTB2JHmnancFGqGNV9ps5hbRqnVlC9oTsKaOHvd0F9o3b9sfGjdCbYUoEIra4ZpTD5jI2ix4Y7RGT1o54)

Presentational Component should be stateless functional component as shown:

![Presentational and containers](https://lh3.googleusercontent.com/D-tLy9oaANymQU1eAUNJkWvezAgoEI_V2y5Ysur4v_AnDZeV8y0IjiZZ1tJ-rV-gkzXEpIe1l77sFzc7bKn830FQUEK-XsglnPTxyY18MoOThZbv57ol02oHLzIsJGAQ6SB1FD8p)

Container Component should be stateful functional component until unless you are forced to use React component lifecycle methods.

![image](https://lh5.googleusercontent.com/2fZr4-VKTP0BN2vqsnrcG3HFFtZnof8oV70SEX2r5eLk9m4g77wasxqWacBRw2wFNPbLjRIFGlxby0XOFYurntg-l2al5OYnVqZ7yvI4WOnb2fw7o1E4CykKL-BxeCIjnUjErHza)

**_Points to be noted:_**

* We can see improved performance when using stateless functional components.These components avoid unnecessary checks and memory allocations and are therefore more performant.
* It will be easy to test a component , if you write the component as simple as possible by splitting presentational components and container components.