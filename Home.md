# Numerex Relase Github Flow (Stratergy)

* Create a new git branch or clone from  github repository

### New github branch 

* local
       git init 

* clone 
       git clone --url 

### Let create a new branch 

* Created new branch at github 

https://github.com/nksharmahsc/demo_numerex_release.git

* clone it locally

       git clone https://github.com/nksharmahsc/demo_numerex_release.git

#### Now this will create a new repo with only one branch (master)


### To check the current branch 
 _USE_ 
       git branch 

To create a new branch from master ,go to master branch and create new branch develop

       git checkout master
       git pull
       git branch develop


Now suppose we have a feature to be release for our product v1.0 and the feature is like create a new text file with your name
so 
we will create a new feature branch let say it LS_01, we will always create new branches from develop

        git checkout develop
        git pull
        git branch LS_01

Now this will create a new branch LS_01 , but this is not selected branch , to go to this branch use
        git checkout LS_01

After going to this branch 
Create a new text file with your name 

Done
push this branch on the github repository 
         git status 
         git add . 
         git commit -m "Added text file with your name"
         git push origin 

Now this feature is complete , so we will create a new pull request , and push the data to develop branch 

after everyone approve the changes , they can merge the pull request into develop

Now let say this was the only feature that has to go into production
so first it will go to qa
so we will cut one release branch let say it LS-release-01
         git checkout develop
         git pull
         git branch LS-release-01


Now we will build our application using the data at this branch and push this for QA testing 
and start working on next feature LS_02
so we will checkout a new branch from develop

         git checkout develop
         git pull
         git branch LS_02

Let say this feature is add your surname text file 

         git checkout LS_02
         git pull

Create a new text file with you surname 
and push the same 

         git status
         git add . 
         git commit -m "Added feature LS02"
         git push origin LS_02


Now while doing this QA raised a bug , 
Data inside the text file should not contain comma 

so we will again checkout the release branch 

        git checkout LS-release-01
        git pull

update the text file , commit push the changes 

        git add .
        git commit -m "bug fix ,removed comma"
        git push origin LS-release-01

#### Now we have made the bug fix push it to QA , QA will verify everything is fine this time

##### So now the build will go to production , 
##### so we will merge the build LS-release-01 to master and then to develop

image

image

> TAG THE RELEASE AS LS-RELEASE-v1.0.0 

        git checkout master
        git pull
        git tag LS-release-v1.0.0
        git push origin --tags

Now if we have next feature for next release say LS-03 again we will cut a new branch from develop 

and do the whole process again .

        git checkout develop
        git pull
        git branch LS-03

Start coding ......

END RESULT

MASTER BRANCH ---RED
DEVELOP      ----YELLOW
BLUE         -----LS-01
GREEN		--LS-release-01 (which went to qa and we added the bug fix in same branch)after than green becomes develop and got merged into master



# Thank you !


