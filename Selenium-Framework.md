Framework:  
1. Defines way of doing the thing
1. Common and structure standard of coding
1. Every member of the team should follow same standard
1. Less difference in type and standard of coding
1. Increase in speed and accuracy of automation process  

**PAGE OBJECT MODEL**  
* Design pattern to structure tests to create web UI elements and actions
* One page class for each web page in application
* Page class- Find the WebElements of web page.
* Page class - contains Page methods which perform actions on those web elements  

**Advantages of Page Object Model**
1. Cleaner code and easy to understand
1. Tests are more readable,flexible and maintainable
1. Reusable code that reduces redundancy of codes
1. Shorten the learning curve for tester and help QA team meets timeline  

**Real Time Example**  
Login Page:  
1. Login with valid credentials
2. Login with invalid credentials and verify error message  

Course Page:  
1. Search for Javascript course  
2. Verify there is only course displayed  

Complete Workflow:  
1. Search for course  
2. Click on it and then click Enroll  
3. Enter payment information(invalid)  
4. Click Enroll

**Framework Structure **   


base(base classes)  
  
|  

pages(page classes)  

|  

tests(test classes)  

|  

utilities(Utility Classes)- Reading data,taking screenshots,doing some additional actions  

|  

configuration files  -data files,configuration files

|  

Screenshots(To store screenshots)  

---------------------
Create new Project>Create python packages for base,pages,test,utilities and configuration files. Directory for screenshots.  
Create home package under test to organize the test classes
Create home package under pages to organize pages(Element finding,clicking,everything move to PageClass)
-------------------------------
* Create a test class for any scenario  
* COnvert a test class in to page class and test class  
* Page class will have the page specific code- find element,click,sendKey etc. and form a method under page class  
* In test class- import the page class method,create object of page class, call the method as mentioned from page class in test class
* COnvert test class to unit test or pytest class


**Refactoring Page Object Class:**  
Add all element as key value pair(locator) in page class  
Convert locator in to web element using for each locator by defining as method and return:     
`def getLoginLink(self):  
`
        `return self.driver.find_element(By.LINK_TEXT,self._loginLink)`
where _loginLink is locator( _loginLink="Login")  

Create method for every action in page object class (e.g: click,sendKeys)  
e.g:   def enterPassword(self, password):
         self.getPasswordField().send_keys(password)

**Creating Custom selenium driver class and add it in under base package**
* 1. Create based driver class under base package
* 1. define element locator type and shorten the code statement
* 1. Add exception code
* 1. Add element presence code
* 1. Add element click or retrieval method
*    Then utilize(import) base driver class to pages> to every page classes:
   pass base class name as parameter to page class and call super under init method of page class
   
**Refractor page object again by utilizing the selenium driver(base package) class method**
Import/inherit selenium driver class to page class
update the method of page class
Convert the code of page class from:
`**    def clickLoginLink(self):**`
        `**self.getLoginLink().click()**`

to 


`    def clickLoginLink(self):`
        `self.elementClick()`

where elementClick is defined under seleniumDriver class(under base class)

**Logging to Automation Framework:**
1. Create logger class to utilities package
1. import logger to seleniumDriver class(base package) and call the logger method
1. Set DEBUG method as defualt 
1. Convert print statement of seleniumDriver class(base package) to log.info

* Write the methods in page class(pages package) and use it in test class(tests package) to call. That is write all the logic or scenario in page class.
* Add conftest(common setup) file under tests package(root level)

----------------------------------------------------------------------------------------------------------------------
Create webDriverFactory under base class package to instantiate the web driver and browsers  

--------------------------------------------
1. Add teststatus class under utility package for better test assertion
1. Import teststatus class to testclass(login_test)
1. Instantiate the teststatus class
1. Replace assert to test status method

------------------------------------------------------------------------------
**Screenshots**
* Add screenshot method under seleniumDriver class(base package)
* Call screenshot method under Test result Pass or Fail Condition