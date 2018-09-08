# How to create a virtual environment for python developer on windows?
We do often need a very fresh environment on developing any application which may not to have that environment anymore after development process. Virtual envirironment may help and can fulfil these requirements for your application. I also need to install virtual environment. Luckily python prodives this facility to python developer. 

In this page I will show you how to --
- **_`create`_** a virtual environment, 
- **_`activate`_** a virtual environment; and 
- **_`deactivate`_** a virtual environment, 

First thing first, let's have a quick look on the Table of contents --

Table of Contents
-----------------
- [List of prerequisites](https://github.com/engrjislam/settings/wiki/Virtual-environment-for-python-developer-on-windows#list-of-prerequisites)
- [Creating a virtual environment](https://github.com/engrjislam/settings/wiki/Virtual-environment-for-python-developer-on-windows#creating-a-virtual-environment)
- [Activating a virtual environment](https://github.com/engrjislam/settings/wiki/Virtual-environment-for-python-developer-on-windows#activating-a-virtual-environment)
- [Deactivating a virtual environment](https://github.com/engrjislam/settings/wiki/Virtual-environment-for-python-developer-on-windows#deactivating-a-virtual-environment)

List of prerequisites
----------------------
Since I am doing on windows machine and the topics covered for python developers, so all you need to have --

- windows
- python

Creating a virtual environment
------------------------------
Your application maybe running on different version in between **_`python 2`_** (python 2.x / python 2.x.y) or **_`python 3`_** (python 3.x / python 3.x.y). So how you will get your python or even whether you install any of a python version ever or not? Well you can check it by --

    python --version

The upper command will give you a python version info currently running on your machine. Go inside the root directory of your application. Now its time to create virtual enviroment.

#### _Creating a virtual environment for python 2_
You can create virtual enviroment on python 2 with --

    virtualenv <name-of-virtual-environment>
 
#### _Creating a virtual environment for python 3_
You can create virtual environment on python 3 with --

    python -m venv <name-of-virtual-environment>
    or
    python3 -m venv <name-of-virtual-environment>

You just need to change **_`<name-of-virtual-environment>`_**. I often give the name as `dev-vir-env` which is meaningful to me as a short form of `development-virtual-environment`. Now, I hope you can see a new directory is created (as **_`dev-vir-env`_**) on your application directory (don't forget to skip/ignore this directory by `.gitignore` while you working with `git`). Yes! you have successfully created a virtual environment named **_`dev-vir-env`_**. Now, let's move to the next step --

Activating a virtual environment
--------------------------------
In the previous step, we created a virtual environment named **_`dev-vir-env`_**. So, now how do you activate this virtual environment or where is the activation script is written?. Well, if you explore the **_`Scripts`_** inside **_`dev-vir-env`_** you should find a script named as `activate.bat`. So, to activate the **_`dev-vir-env`_** you just need to run the following command from the root of your application directory --

    dev-vir-env\Scripts\activate

You will see **(dev-vir-env)** just before the root of your application directory if your virtual environment is activated successfully.

Deactivating a virtual environment
----------------------------------
So far, we have created and activated the virtual environment. So now you may ask, how do you deactivate this virtual environment or where is the deactivation script is written? Well, if you explore the again **_`Scripts`_** inside **_`dev-vir-env`_** you should also find a script named as `deactivate.bat`. So, to deactivate the **_`dev-vir-env`_** you just need to run the following command --

    deactivate

You will see no **(dev-vir-env)** (as a result of the previous step) just before the root of your application directory if your virtual environment is deactivated successfully.