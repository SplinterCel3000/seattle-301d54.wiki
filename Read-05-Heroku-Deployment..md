(these are my notes on the install. I take these to try and learn and remember the commands and what they do.) 

Heroku setup and install. 

Download the program and install. 

After words go to your CMD to get to the heroku login 

command heroku login 
$ heroku login
heroku: Press any key to open up the browser to login or q to exit
 ›   Warning: If browser does not open, visit
 ›   https://cli-auth.heroku.com/auth/browser/***
heroku: Waiting for login...
Logging in... done
Logged in as me@example.com


Run all the commands to check each pre req to make sure its installed and up to date. 
node --version
v12.13.0
npm is installed with Node, so check that it’s there. If you don’t have it, install a more recent version of Node:

npm --version
6.11.3
Now check that you have git installed. If not, install it and test again.

git --version
git version 2.17.0


Cloning local versions

git clone https://github.com/heroku/node-js-getting-started.git
cd node-js-getting-started

This will give you everything you need. 


Deploying the app. 

heroku create
Creating sharp-rain-871... done, stack is heroku-18
http://sharp-rain-871.herokuapp.com/ | https://git.heroku.com/sharp-rain-871.git
Git remote heroku added

When you make this a git.remote is also made and added to the repo

Now to full deploy the code 
git push heroku master
Counting objects: 488, done.
Delta compression using up to 8 threads.
Compressing objects: 100% (367/367), done.
Writing objects: 100% (488/488), 231.85 KiB | 115.92 MiB/s, done.
Total 488 (delta 86), reused 488 (delta 86)
remote: Compressing source files... done.
remote: Building source:
remote:
remote: -----> Node.js app detected
remote:
remote: -----> Creating runtime environment
remote:
remote:        NPM_CONFIG_LOGLEVEL=error
remote:        NODE_VERBOSE=false
remote:        NODE_ENV=production
remote:        NODE_MODULES_CACHE=true
remote:
remote: -----> Installing binaries
remote:        engines.node (package.json):  12.x
remote:        engines.npm (package.json):   unspecified (use default)
remote:
remote:        Resolving node version 12.x...
remote:        Downloading and installing node 12.13.0...
remote:        Using default npm version: 6.12.0
       ....
remote: -----> Build succeeded!
remote: -----> Discovering process types
remote:        Procfile declares types -> web
remote:
remote: -----> Compressing...
remote:        Done: 19M
remote: -----> Launching...
remote:        Released v3
remote:        http://sharp-rain-871.herokuapp.com deployed to Heroku
remote:
remote: Verifying deploy... done.
To https://git.heroku.com/nameless-savannah-4829.git
 * [new branch]      master -> master

At this point the app is deployed and should be up and running but to make sure run this. 

heroku ps:scale web=1

you can visit the URL or just use 

heroku open 
this will let you view the page. 

To get some more information on whats happening use
heroku logs --tail 
this will give you timed based events of things happening 
use control+c to stop it. 



