**# ## ### Welcome to the HA wiki!**

This is a test automation project, which I really enjoyed putting together, because I enjoy automation development.

### ## Frameworks and Libraries Used:
It is a Maven Project, why maven? because it is a repository that has a lot of libraries that can be leveraged for automated testing

Testing Framwework: 
TestNG http://testng.org/doc/index.html

Test cases can be found in the following package:
/onlineStore/src/test/java

API Automation Framework:
Jackson, Jersey
3 tier architecture
****No Page Objects, but Classes that are used for mapping JSON to Java Objects. 
Normally I also create a keywords layer, not seen in the scope of this project and a test cases layer as I do for the UI Automation section. Read UI Automation section for further explanation on this approach.
When putting together API frameworks, I normally have generic libraries for the web requests. The keywords do a post/put/delete type of action and then a get request to verify that the action in deed took place, not only validating a 2xx in the response.

UI Automation Framework:
Selenium 2.53
3 tier achitecture that focuses in the following:
**- Page Objects:** that is having classes that are dedicated to the WebElements that are used for testing
**- Keywords:** a lot of the actions and validations in an interface are repeated from test case to test case, via the use of keywords, the concept of reusage and minimizing maintenance is addressed. This is what I like calling the business logic layer, which takes care of utilizing the webElements in the Page Object in order to take actions in the interface. This layer can also aid in validation.
**-Test Cases**: for the most part test cases should be pretty flat, calling keywords with data. That is what they are the drivers of the keywords. With testNg the test cases can potentially be data driven via the use of data providers.
In this project, I am using the Chrome Driver, it is hardcoded, that would normally be a parameter in the Test Variables.

How does this look in the long run:
- API and UI keywords created for projects that have both interfaces, would have same or similar method signatures. Users of the framework can use keywords from either the API package or the UI package depending of the objective of the test case.
- Parameters passed from Continuous Integration, like Jenkins
- Results that are emailed to the team members 
- Use of surefire reports, since it is a maven project


