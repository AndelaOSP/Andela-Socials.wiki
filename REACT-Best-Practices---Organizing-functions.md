# **Use Accessor Functions**

For better code refactoring move all your functions which do filtering, parsing and other data transformation logics into seperate file and import them to use those functions inside your connect method of react-redux as shown.

![image](https://lh5.googleusercontent.com/aQP4joad3scG74wpOWwg-pNKWMCsW0ygOgcfSPcUaHU0JF9rYlIbKGt7RqJJP2YwG_rjtHmt2MOdafiou6YmtsXw5Ppq8o-CMRXIHMAaiqJw54sdeek-Ij-vVmn4kcaC0zeTSbQg)

![image](https://lh4.googleusercontent.com/2HyEiz8y8h2tfUWtIvRl21N6oNTOj1dQlq_F26c6QFNevPE6STgl666UGW9fgwH0CU3lgfauLk1gx7xdnJNc0M0NAsa95PGtg5GXvSR4ZxTG1jkZNbhZqlxoBJ1OwOLL5ZDK20kU)

By doing this, it will be easy to add flow types for your functions.