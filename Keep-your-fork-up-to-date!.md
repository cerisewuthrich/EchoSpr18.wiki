Before coding in the class project, always make sure that your fork is up to date. To do this, open a Git Bash shell and do the following:

1.  Make sure that you have identified in your config file what "upstream" means.  Navigate to the directory on your local machine where your local repository exists.  
2.  Issue the command:   git config -e
3.  If you don't see [remote "upstream"], issue the command:

    git remote add upstream https://github.com/cerisewuthrich/EchoSpr18.git

4.  Now issue this command (which pulls the latest code from upstream into your local repository):

git pull upstream master

5.  Now the latest code is on your local machine.  Make sure that this compiles and then push this to your git repo: 
git push

6.  Now start making changes on your local machine.  When you are finished, you are ready to commit.


