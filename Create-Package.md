In this section we will learn how to build your first **pypi package**
## Build your first pypi package 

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

