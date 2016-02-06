# Intro
Here is a Github tip that may help if you get stuck updating the class repo or any repo. (Note: this only applies because of how we are using the class repository. In a project situation there would be a different course of action, outlined below.)

## The easy way to get the class changes:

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