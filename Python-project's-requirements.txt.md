# How to list python project's requirements?

There may have a possibility to forget the list of dependencies that were required and used for a specific python project during the development phase. You can check all the installed packages by `pip freeze` command. There are some problems with this `pip freeze` command. You will find the reasons, [Why not pip freeze?](https://github.com/bndr/pipreqs/blob/master/README.rst#why-not-pip-freeze)

Table of contents
-----------------
* [Getting started!!](https://github.com/engrjislam/settings/wiki/Python-project's-requirements.txt#getting-started)
* [Installation](https://github.com/engrjislam/settings/wiki/Python-project's-requirements.txt#installation)
* [Usage](https://github.com/engrjislam/settings/wiki/Python-project's-requirements.txt#usage)
* [References](https://github.com/engrjislam/settings/wiki/Python-project's-requirements.txt#references)
* [Conclusion](https://github.com/engrjislam/settings/wiki/Python-project's-requirements.txt#conclusion)

Getting started!!
-----------------
You can list those requirements by `pipreqs` to `requirements.txt` for any specific project. So let's get started!

To do this we need --

1. `python` installed on mechine,
2. `pip`  should be installed, and also
3. `pipreqs`

Installation
------------
We assume that you have already installed `python` as well as `pip`. Let's move to the next and that is installing `pipreqs` into the system.

    pip install pipreqs

Usage
-----
Now let's make a `requirements.txt` file that will list a python project's requirements/dependencies of course along with the version. 

    cd path/to/project

If you do not have any `requirements.txt` file into the project directory then just run the following command

    pipreqs .

If you have a `requirements.txt` file already into the project directory you can, of course, regenerate this by `--force`

    pipreqs --force .

I hope you can see `requirements.txt` is created by `pipreqs` successfully. 

References
----------
1. [Stackoverflow](https://stackoverflow.com/questions/32390291/pip-freeze-for-only-project-requirements)
2. [Github](https://github.com/bndr/pipreqs)
3. [IdiotInside](https://www.idiotinside.com/2015/05/10/python-auto-generate-requirements-txt/)
4. [RealPython](https://realpython.com/flask-by-example-part-1-project-setup/)

Conclusion
----------
A proverb goes that _**Knowledge is power**_. I always warmly welcome you to share your knowledge with me and others to make things easy and better enough to understand and implement as it should be. Please let me know if you find anything wrong with this simple but essential step for me as well as others.

***

```
BOOM you are good to go!
(-_-)
$ Happy Coding!!
(-_-) 
Cheel <==> Cheer
```