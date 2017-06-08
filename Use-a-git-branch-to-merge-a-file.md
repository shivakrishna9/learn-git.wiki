$ cd ~/repos/mygitrepo/


git branch testb


$ git checkout testb 


$ git status 


$ git add new-file


$ git commit new-file -m 'making a change in a branch' 


$ cd ~/repos/mygitrepo/


$ git status 


$ git checkout master 


$ git merge testb


$ git branch -d testb


$ git status 


$ git push origin master 