# Intro
Here are some Github tips that may help if you get stuck updating the class repo or any repo. The first option is the "proper" way.  If that doesn't work then there is on harm in downloading a new version of the class repo, described in the second section below. (Note: this only applies because of how we are using the class repository. In a project situation there would be a different course of action, outlined below.)

## The "Proper" Way
#### Explanation (If you are interested)
This situation will arise if you have made changes to the files that you downloaded from the class repository. Here is an example of what has happened:
1. On Monday in class you downloaded the class repo.  

2. In class you made some changes to files during the workshop and saved them locally. (You can't upload them because it is my repository, right?)  

3. On Wednesday, I made changes to the server and then told you to do a ```git pull``` those changes to your local machine.  

4. Now think about this: 
* on your machine you have Monday's server code + personal changes that you made and saved.     
* Github on the server know about Monday's code, right? And it knows about Wednesday code. Basically, it only knows about the code that has made it to the server. 
* Github does not know about your code because it is only on your machine.
* When you try to add the new Github code to your local git it complains because it doesn't want to obliterate what you have done by adding new stuff.

### The solution
Enter the following commands (anything after _#_ is a comment. Dont'enter it):
```
git checkout master
git fetch origin master
git rebase -i origin/master

# another screen is going to come up now..prompting you to enter a message
# this should be the VIM editor if you are on Mac. I am not sure what happens on Windows
# All you want to do is save this message...Try entering the following:

: #just a colon and press return. The cursor should move to the bottom of the screen
wq #just type 'wq' and press enter
```

The issue is that you copied a version of the repository from the server. Since you did that I have made changes and added them to the server. Your local version of the repository is now old and you have made changes. Github then doesn't know how to add the new files that I have added to the server.


## Do Over: The easy way to get the class changes:

1) Delete the Main class repository. _(This is the bytezen IML400 folder).  

2) Clone a fresh copy of the site with 1 of these  commands in the terminal:

* option 1 (this will create a new folder called IML400 with the course contents in it):
```
git clone https://github.com/bytezen/IML400.git
```
* option 2 _(this will create a new folder with whatever you put after the IML4.git)_
```
git clone https://github.com/bytezen/IML400.git someFolderNameOfYourChoice
```

3) After you have cloned the repo then you can go into the folder and see the most recent version of everything.  
If you want to see the course website then:
```
git checkout gh-pages
```
If you want to see the files for the workshop then:
```
git checkout master
```
_(note: if you are already on master then this will not do any harm)_