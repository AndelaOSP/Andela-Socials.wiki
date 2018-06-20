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