To move into different branches use the command
`git checkout <branch id here>`

When working be sure to be working on either the dev branch or a branch specific to what you are working on such as userLogin, createDiscussions, editDiscussions, etc...

Lastly to create a new branch you must first checkout the branch like so <br/>
`git checkout -b <branch id here>`<br/>

After doing this you must then commit and push the branch to create it, do that a follows <br/>
`git commit -a -m "Some commit message saying creating new branch"`<br/>
`git push origin <branch id here>`