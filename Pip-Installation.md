# How to install pip?
**_`Pip`_** is widely an essential tool to install python dependencies on your machine. You can say it as a dependency manager for python. You may notice a mostly used command in any python project like -- 

    pip install -r requirements.txt

You may get errors that your machine do not know about the **_`pip`_** command. So then you need to install **_`pip`_** in your local machine. You may ask, how to do that? Well let's get started!

Table of contents
-----------------
- [Prerequisites](https://github.com/engrjislam/settings/wiki/Pip-Installation#prerequisites)
- [pip installation](https://github.com/engrjislam/settings/wiki/Pip-Installation#pip-installation)
- [Example](https://github.com/engrjislam/settings/wiki/Pip-Installation#example)
- [References](https://github.com/engrjislam/settings/wiki/Pip-Installation#references)

Prerequisites
-------------
I hope you do have
- windows
- python

pip installation
----------------
Make sure **_`python`_** has been installed in your system. How do you do that? Well do --

    python --version
 
First of all, you need to [download pip file](https://bootstrap.pypa.io/get-pip.py). Now do --

    cd path/to/<location of get-pip.py>
    python get-pip.py

Example
-------
I often download the _`get-pip.py`_ file to the Desktop. So, open your command prompt and do --

    cd Desktop
    
make sure you got **_`get-pip.py`_**. How do you do that? Well do --

    dir

You may get something like --

    .
    ..

    get-pip.py

 Now you can run **_`get-pip.py`_** command with --

    python get-pip.py

References
----------
1. [Pip documentation](https://pip.pypa.io/en/stable/reference/pip_install/)

That's it --