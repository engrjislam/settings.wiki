# Git Basic
I often need to keep my things available from any location at any cost especially for coding. Normally I use google drive but for coding and even for text based document (as reference for myself for later instuction how I did before?) I often use git. This will show few basic commands related to git. I will show few step with github. Lets get started ...

##### Creating git repository
The very first step is to create a new repository to github account. 
- Click on `New repository`
- Give a unique `Repository name` next to `Owner`. I name it `pisensors`
- Provide a few `Description (optional)`
- Choose accessibility as `Public / Private`
- Leave following for now
  * `Initialize this repository with a README`
  * `Add .gitignore`
  * `Add a license`
- Press `Create repository`

##### Project setting
- Open `cmd` (Windows) or `teminal` (Linux)
- Make a directory named `pisensors` and change directory to it
    
    mkdir pisensors
    cd pisensors

##### Git basic commands
Before playing with Git make sure weather the software/application is installed or not. There may have several ways and recommendations to check this but I personally try do so with checking the version of that application. For git it is:  

    git version

  - Creating new repository:

        git init
        git config --global user.email "engr.jislam@gmail.com"
        git config --global user.name "Johirul Islam"
      
    To set your account's default identity (omit --global to set the identity only in this repository). Now, let's add remote repository

        git remote add origin https://github.com/engrjislam/pisensors.git

##### Git common commands for new and old repository

  - Checking status:

        git status

  - Creating file:
 
        echo "# pisensors" >> README.md

  - Adding changes:

        git add file1 [file2]
        git add directory1 [directory2]

    put `.` to add all changes made at the current working directory.
       
        git add .

  - Committing changes 
 
        git commit -m "first commit"

  - Push on a branch

        git push -u origin master
    
    Replace branch name from `master` to your preferred branch name.

    > N.B: push command requires the github credentials (username/email and password).

Conclusion
----------
A proverb goes that _**Knowledge is power**_. I always warmly welcome you to share your knowledge with me and others to make things easy and better enough to understand and implement as it should be. Please let me know if you find anything wrong with this simple but essential step for me as well as others. I also welcome you to share this with others as a reference or guide. Thanks in advance.

***

```
BOOM ! you are good to go!
(-_-)
$ Happy Coding!!
(-_-) 
Cheel <==> Cheer
```