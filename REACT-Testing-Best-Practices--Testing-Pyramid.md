# **The Testing Pyramid**

The Testing Pyramid is a functional test development approach that divides tests into three layers: unit, integration, and end-to-end.
* **Unit tests** are white-box tests that verify individual “units” of code, such as functions, methods, and classes. They should be written in the same language as the product under test, and they should be stored in the same repository. They often run as part of the build to indicate immediate success or failure.
* **Integration tests** are black-box tests that verify integration points between system components work correctly. The product under test should be active and deployed to a test environment. Service tests are often integration-level tests.
* **End-to-end tests** are black-box tests that test execution paths through a system. They could be seen as multi-step integration tests. Web UI tests are often end-to-end-level tests.

Below is a visual representation of the Testing Pyramid:
![](http://res.cloudinary.com/dd3lv0o93/image/upload/v1530194812/Screen_Shot_2018-06-28_at_3.03.07_PM_sp0vku.png)
***The Testing Pyramid***

From bottom to top, the tests increase in complexity: unit tests are the simplest and run very fast, while end-to-end require lots of setup, logic, and execution time. Ideally, there should be more tests at the bottom and fewer tests at the top. Test coverage is easier to implement and isolate at lower levels, so fewer high-investment, more-fragile tests need to be written at the top. Pushing tests down the pyramid can also mean wider coverage with less execution time. Different layers of testing mitigate risk at their optimal returns-on-investment.


