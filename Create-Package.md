In this section we will learn how to build your first **pypi package**
## Build your pypi package 

1. Create a package
    - Prepare your code to share
    - Create the **__init__.py** file

2. Create the **License** and **README** files
    - License.txt will tell users the terms and conditions under which they can use your package. 
    Go to   and copy and past into your file the [MIT license](https://opensource.org/licenses/MIT)

    - README.md will simply tell users what your package is

3. Create **setup.py** file 
	
4. Install the required packages with _pip_ or _pip3_

    - **Setuptools** : Setuptools is a package development process library designed for creating and distributing Python packages.  

    - **Twine** :  The Twine package provides a secure, authenticated, and verified connection between your system and PyPi over HTTPS
    


5. Run the command to generate your source distribution : 

> python setup.py sdist bdist_wheel

![image](https://user-images.githubusercontent.com/110971938/191264212-9534c9e2-9c6c-4857-8ad1-ec36449be1ad.png)

6. Register yourself
> https://pypi.org/account/register

7. Run the command to upload package :

> twine upload --repository-url https://upload.pypi.org/legacy/ dist/*


8. Test the package  
> pip install   _packagename_

### How to run python files without typing python
Steps to follow to run your python code without typing **python filename.py**.

You can simply run by typing filename if you follow these simple steps.

**Step 1 : Add shebang line as first line in your python code**

> #### !/usr/bin/python3
This line tells about the location of interpreter.

**Step 2 : Make your python file executable**

In terminal, go to your directory where your python file is located and type the below command.
> #### chmod +x filename.py