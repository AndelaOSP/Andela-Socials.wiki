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

# **Props**

Props provide configuration values for your component.
1. Always use camelCase for prop names. Props can also be seen as attributes, and the convention set by React is to use camelCase for JSX attributes. Which makes it a good practice to always use camelCase for props.

![image](https://lh5.googleusercontent.com/TGWO5r55AbHkAfPgt3tuu7BKuqXaVI8DZm1eFXWr1fAUZVLpv0_k050u--UU2-b0g1iOBan0DsNHD1e0Yo5twlnNLXk9CsIw2m4KcZ79wVMFhOE_7KsXmmxaTrG8-yVcWqUBddgX)

2. Omit the value of the prop when it is explicitly true.Even if we don’t assign true value to a prop, It’s considered as a true value, so there’s no need to assign ‘true’ as a value to the prop.

![image](https://lh4.googleusercontent.com/ielrsOgA1SY_jCZ05UmzX9MDrS_bM5IRCz3NC9G87BLQxkZ179PIoFa9yeGoUVKmIh6Tc6rzhZv_rNPrRtHv9xXJNLjBzR-8gB7NH7kZlHvxyWSjQJlgBcem1w6s6iNwm84xJg4H)

3. Avoid using an array index as key prop, instead use an unique **ID: DO NOT USE THE INDEX OF AN ITEM AS ITS KEY WHEN RENDERING A LIST**.
Don't do this:

![image](https://lh4.googleusercontent.com/p6vZkdUqXhHk8iCT_QEIFT4my1_4oPxzY8WLcJX2Iq7hw3ayMZr56vm4HbliYafTBZEfaLBNNE0B_O-UdVfVxCmZnhVZTk-_9WQgvu1apT4dO79mHXv_ZNpaEAewtYFBesIBmx89)

The key is the only thing React uses to identify DOM elements. What happens if you push an item to the list or remove something from the middle? If the key is the same as before, React assumes that the DOM element represents the same set of components as before. Which is not the case, this is why it is advised to USE A UNIQUE ID. 
Each item should have a permanent and unique property. Ideally, a unique id should be assigned to each item at the time of creation. So it’s written out something like this:

![image](https://lh4.googleusercontent.com/azzJmrSWLobGCWjy24m1n_qg63jQRYm5ToSDe5koTLbca_unOCYAvBpsFpZm4EDbQFMY91yR6zmYWqyhJpTpwsSIr7tnCTGcWmtEmhSc3sCy5BSE5ajcVj6BwAVTzJ2-NACVZNZJ)

4. Always define explicit defaultProps for all non-required props. Providing defaultProps means the reader of your code doesn’t have to assume things, because they’ll know the default value for the prop just by looking at defaultProps while rendering components

![image](https://lh5.googleusercontent.com/5-4GE_qBAceforPEYKfGLvLBXV08TRjYVHj6qTnfdgyJiULR_MU3midPaGUnktwy0OHE9iCtnluXseC-Z0XAYfjybzFuM1Fs_2DAy--f0USvYd-kw30CiXa-fxum1vwJOJVA7mRp)

# **Actions**
**1. Use bindActionCreators for dispatching actions**
Redux’s event dispatching system is the heart of its state management functionality. However, it can be tedious to pass down the dispatch function as a prop to every component that needs to dispatch an action.

Avoid this.

![image](https://lh6.googleusercontent.com/OkAqg-mvghz8JnkDSvy7VEWu02c71KOf_lnPove1Zul2YVNvEsumFpbJyp3IXUlo7KEdbCcTlrN4kTgPSgtQxXT6GCvTwZMAn73x7TiBz7SN5gpicl8IFvFsaLRQy3y3sr67JpED)

Avoid this.

![image](https://lh4.googleusercontent.com/4MLSMA0qfF_o22ks029raAF6JJs8D14KRaC7jvPtVmOfLmBANxBBLbhY8ogjokNYlsRq2fTO2GsgYYUibaRuCBdPibcPpq1fOxVBV5lYVzZ_Ae_I5JeCWxLp5EQHDW9WBxjDtRsL)

instead do this

![image](https://lh6.googleusercontent.com/lCjUGEfFrbTewSERvISeqK--pvnY6_Xc1xCHi-lAbmBvmcntNzN-M-gRSsM1jdgATYZhoFA656dXzEhgaYfe6O2viBcePt25l4436L3iHa0uVgNfncWuzKdFkxa_S7vBRuXMcXq4)

In the above code `filterTalentPoolDataBySkills` in `bindActionCreators` is available as `this.props.filterTalentPoolDataBySkills` to dispatch your action. It will make it easier to maintain the code for long run.

# **Avoid using setState and component lifecycle hooks with Redux:**
Manage the application state using redux store when it is in global state. Avoid using setState in your component when you are using state management libraries like redux. Use component state when it makes sense ie. A Button component that shows a tooltip when hovered would not use Redux.

Avoid Doing this.

![image](https://lh3.googleusercontent.com/SMKOPQy1nVRLMDpo0Aomq0w4YcTTX2s9JydmUkA60BffDk0bQVtIJuD6k2RoL49bSWjLaaAIzeJN_WkvUuCfAn510x9obdriwVgQ5VvD-T6B-UzNUB4aejRRfF7IdtlkBiU8hH9u)

Instead do this

![image](https://lh3.googleusercontent.com/EorwQjoxpFu9jRgAHrOGD1FaVDpei7CJEJZsI5m97fYOJUVDxqE7GXpNrs0koSH__jH3hnDZit4CVhOw5uaV6p1b645Wte4SoPDjjZ22Gc1nmKvfl8v2fvfrTK273S4ZtK6sHuoY)

Here we used the redux store to get state and render it in the view directly. There is no need of using setState and component lifecycle hooks again. Redux is there to do the state management job for you.

# **Use .bind() in best way**
There are two ways of binding the custom component’s `this` scope.
1. Binding them in constructor.(Do this)

![image](https://lh5.googleusercontent.com/hUyxF9d1J4XJW6CsgupDMR96oxl4dikeEU1fYKxRr9GWhgaeeMcMEPgNxsvQQ4We4fk6Vspkmzgu8eYwHjlmkICRWRVbOWKXvxTQLn7IIo5W57-DzGeYL3ylg-9qDPy05Ae2FLEM)

With this way only one extra function is created at the time of component creation, and that function is used even when render is executed again.

2. Binding at the time of passing as prop value (Avoid this).

![image](https://lh3.googleusercontent.com/aHDdiOzVfCRAw0ckEzYiRYs7XjKPDhEa7dROHMqMn4_gGjVs9Ee1VreEYvGu8EMDrJX4WhsAtDoS5P703znxuQkAjCsi77e9AXpJLii9kUiwDJrFpqg8ejbHwb3Ufyjbk9US-wml)

`.bind()` method creates a new function each time it is run, this method would lead to a new function being created every time when the render function executes. This has performance implications. In small applications we cannot notice them, however in large applications we can notice them.

Solution:
* It's better to bind your custom functions in constructor.
* There is a Babel plugin called [Class properties transform](https://babeljs.io/docs/en/babel-plugin-transform-class-properties/) . You can write auto-bound function using the fat-arrow syntax.

![image](https://lh6.googleusercontent.com/Ujzg24my-EQY913mSVzDWFh5mUyaxHfNrzQZ4EKpe6tqiJlaVJx7MAdJFgVbMN5VzdSGuaPhTmt8p5WLhyVQpoXu5MzF4fubykCT17EqHFxHuUykQeWMEv6mBC8mWkAXN2nyBzwb)

If we see the above code there are no functions to bind.

# **Use Accessor Functions**

For better code refactoring move all your functions which do filtering , parsing and other data transformation logics into seperate file and import them to use those functions inside your connect method of react-redux as shown.

![image](https://lh5.googleusercontent.com/aQP4joad3scG74wpOWwg-pNKWMCsW0ygOgcfSPcUaHU0JF9rYlIbKGt7RqJJP2YwG_rjtHmt2MOdafiou6YmtsXw5Ppq8o-CMRXIHMAaiqJw54sdeek-Ij-vVmn4kcaC0zeTSbQg)

![image](https://lh4.googleusercontent.com/2HyEiz8y8h2tfUWtIvRl21N6oNTOj1dQlq_F26c6QFNevPE6STgl666UGW9fgwH0CU3lgfauLk1gx7xdnJNc0M0NAsa95PGtg5GXvSR4ZxTG1jkZNbhZqlxoBJ1OwOLL5ZDK20kU)

By doing this, it will be easy to add flow types for your functions.

# **Writing cleaner code using ES6 Features**
Writing cleaner code will make it easier understand and maintain the code. ES6 features will give us much cleaner way of writing code in React.

1. **Use Destructuring & spread attributes:**

Avoid this.

![image](https://lh5.googleusercontent.com/hIqWpMr9QJ-YeJsQxMCD8p6wWPRVHzy1ZxdsPuSZ4-MCQd1NWmIaQLwIm0llRP-vKyuJxLovh7G-IFbSCTFmDuHJDcRdMQGyFDLxw-5W7Kew1P5dTtjLGbqqijx2Y3dzLo4STQ7b)

Instead do this.

![image](https://lh5.googleusercontent.com/dqrtm_bYm3b-RrsjOHIXiSh-q-KRys-p9VNibAuFZDbuJcI-rc0Le3pYq8nftbfSdfNVysiV8xW3eZTCv2mOrykpRiWZk8-OENIXJC88DsBLkTUcCBMuUSijVf2tb7-GaoOcMhxP)

2. **Use Arrow functions**

Avoid this:

![image](https://lh4.googleusercontent.com/nZJHO-YCFQGbONF4XMIQtTC_PzUN0otd7kncCC92aV2eOMMi56mB1WFuOxOV7PtryQMpW4au33cq6R5d9hhzS6r7wQ1We70ftPdiU5WUH3oITwZL72_LbRSW-dHV000VL20KcgIV)

![image](https://lh4.googleusercontent.com/paS5GfGTyXA9r9tVCrf5N7Cd491e7xpwN0uBo-4_DmCR3MGqpJcCmJyAbMYL9CRvwuqOpP9RsPspQsTJEQtj2MAafdIJD5rLIpgW_TavswcU0vcJDEYp_aix0HTBIUmsBPxmlahv)

# **Use Flow Types**
As the javascript project grows without typing, the more difficult refactoring will become. The larger the project the higher the risk when refactoring. Using type checking may not completely eliminate risk but it will greatly reduce it.

**Benefits in using flow:**
* On time detection of bugs or errors.
* Communicates the purpose of the function.
* It Scales Down Complex Error Handling.
* Wipes Out Runtime Type Errors.

# **Use axios library for http requests over jQuery ajax**
Fetch API and axios are the most preferable ways of making http requests. Between those two there are some advantages of using axios library. 

They are:
* It allows performing transforms on data before request is made or after response is received.
* It allows you to alter the request or response entirely (headers as well). also perform async operations before * request is made or before Promise settles.
* Built-in XSRF protection.

# **Use styled-components to style your components**
The basic idea of styled-components is to enforce best practices by removing the mapping between styles and components. This way, you can collocate your components with their corresponding styles , resulting in localised class names that do not pollute the global css namespace.
When using styled-components, do not forget to [plugin to support syntax highlighting in strings](https://github.com/styled-components/styled-components#syntax-highlighting) or maybe create a new one.

Example:

![image](https://lh6.googleusercontent.com/1W2Y6hDASb1wQMkKTeJqhWovxGao4kh6ZEMYviSdLPDu3aHHviPe7tbTz2WW8T0jvCzY0RyiTA-w6R3GLxmvMUKRkMgB4oAXQZdiII-4KcoXJbCRuxST0wQ45i9U0V988Zll3C1s)

# **Test your React components**
The goal of unit testing is to segregate each part of the program and test that the individual parts are working correctly. It isolates the smallest piece of testable software from the remainder of the code and determines whether it behaves exactly as you expect. We can find bugs in early stage. For more on testing in this project, checkout the [Testing Best Practices section](http://link.to.test.section) on this wiki.

# **Folder Structure**
Folder structure is very important when there is a large project at hand, because if the files are not well placed or segregated, developers often get confused and waste precious time looking for files.

--sugest folder structure here with clear definition of the contents of each folder--



