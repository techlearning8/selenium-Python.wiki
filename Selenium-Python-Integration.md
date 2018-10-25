**Python installation:**
Download latest version(3.x) of python installer(.exe) and Install with auto environment variable set
Check if python installed correctly,type the command in command prompt- python
Python version should show up in command prompt

**Python IDE installation:**
Download any python IDE, Pycharm(Community Edition) is preferable
Keep the same source folder for installation and complete the installation

**Selenium installation for python:**
Type command in command prompt: pip3 install selenium
Check if Selenium is installed - Pycharm Setting>Project Name>Project Interpreter(Selenium should show up)

**Install Pytest**  
Type command in command prompt: pip3 install pytest  


**Pytest naming conventions**
File names should start or end with “test”, as in test_example.py or example_test.py.

If tests are defined as methods on a class, the class name should start with “Test”, as in TestExample. The class should not have an __init__ method.

Test method names or function names should start with “test_”, as in test_example. Methods with names that don’t match this pattern won’t be executed as tests.

Calling pytest --collect-only is a useful way to see what tests pytest will discover, without actually running the tests.

**How to run pytest in command line multiple ways:**    
Run the tests in module : py.test test_mod.py    
Run all test below some path : py.test somepath  
Only run test_method in test_module : py.test test_module.py ::test_method  
To print statement : -s  
Verbose: -v  
To see path of a directory -right click on folder and copy path.  


**pytest-sample code**

`import pytest

#setting fixture means allowing to run setup before method has the parameter passed

@pytest.fixture()  
def setUp():  
    print("Run this before every method")

def test_methodA(setUp):  
    print("Runing method A")

def test_methodB(setUp):  
    print("Runing method B")

#Use command to see detailed output for each test: py.test -v -s`

**More about pytest fixture:**  
#setting fixture means allowing to run setup before method has the parameter passed  

@pytest.yield_fixture()  
def setUp():    
    print("Run this before every method")    

#fixture anything before yield keyword runs before every method and after yield keyword runs after every method    
    
    yield    
    print("Run this after every method")    



-------------------------------------------------------------------------------------------------------------
**Running test case in order**  
install ordering package: pip3 install pytest-ordering
Refer : https://pytest-ordering.readthedocs.io/en/develop/


----------------------------------------------------------------------------------------------------------------
**HTML Report**  
Install Pytest HTML plugin:

pip3 install pytest-html  

To generate HTML report :  Run the below command
py.test -s -v pytestPackage/test_case_demo1.py `--html=htmlreport.html`
