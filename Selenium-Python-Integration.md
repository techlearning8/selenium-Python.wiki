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

**Pytest naming conventions**
File names should start or end with “test”, as in test_example.py or example_test.py.

If tests are defined as methods on a class, the class name should start with “Test”, as in TestExample. The class should not have an __init__ method.

Test method names or function names should start with “test_”, as in test_example. Methods with names that don’t match this pattern won’t be executed as tests.

Calling pytest --collect-only is a useful way to see what tests pytest will discover, without actually running the tests.