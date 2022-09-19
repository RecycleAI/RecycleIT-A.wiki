## In this section we will learn how to build your first **pypi package**

1. Create a package (an __init__.py inside)
2. Make LICENCE.txt file in root folder
To see MTI Licence open http://opensource.org/licenses/MIT
Note : Set year and replace <COPYRIGHT HOLDER> with author name and leave the rest of file as exist
Copyright <YEAR> <COPYRIGHT HOLDER>
....

Let's jump to next step... 

3. Create setup.py file 

setuptools.setup(name='......',
      version='0.1',
      description='Python Distribution Utilities',
      author='.....',
      author_email='......',
      packages=setuptools.find_packages(),
      classifiers=[
          "Programming Language :: Python :: 3",
           "License :: OSI Approved :: MIT License",
           "Operating System :: OS Independent",
],
     )
 4. Install the required packages
## To build your first pypi package 

1. Create a package
2. Make LICENCE.txt file
3. Create setup.py file 
4. Install the required packages 

    - Setuptools
    - Wheel : pip install setuptools wheel
    - Twine:  pip install twine
    - Tqdm :  pip install tqdm

5. Run the command to create **_whI_** file : 

> python setup.py bdist_wheel


6. Register Yourself
> https://pypi.org/account/register

7. Run the command to upload package :

> twine upload --repository-url https://upload.pypi.org/legacy/ dist/*


8. Test the package  
> pip install    _packagename_
