# Using Git in Eclipse
If you are **not familiar** with git, [**click here**](https://try.github.io/levels/1/challenges/1)
* [Clone](#clone)
* [Add File](#add-a-file)
* [Pull](#pull)
* [Push](#push)
* [Commit](#commit)
* [Branch](#branch)
* [Merge](#merge)
* [Resolve a Merge Conflict](#resolve-a-merge-conflict)
* [Setup a new Repository](#setup-a-new-repository)

***
### Clone
Creates a copy of the project on your system

1. Right click in you Project Explorer
2. Click on **Import**
3. Expand Git then click on **Projects from Git**
4. Click on **Clone URI**
5. Enter the projects git URL into the URI then your git username and password into the fields bellow then click next
    * The username and password are optional if you will never send anything to the server
6. Select the branches that you will be working with then click **Next** then **Finish**

***

### Add a file
Files and folders are not automatically added to th git Repository<br/>
During a merge conflict, the conflicting files are automatically removed and will need to be added manually after they have been fixed

1. Right click on the file or folder that you want to add
2. Go to **Team** then click on **Add to Index**

***

### Pull
Gets the changes for the current branch from GitHub

1. Right click on you project 
2. Go to **Team** then click on **Pull**

***

### Push
Sends the changes to GitHub

1. Right click on your project
2. Go to **Team** then click on **Push to Upstream**

If you get a **non-fast-forward** error
1. Do a **Pull**
2. If you get a merge conflict then resolve it
3. Do a **Push**

***

### Commit
Takes note of what changed

1. Right click on your project
2. Go to **Team** then Click on **Commit**
3. Drag files that have changed from **not staged** to **staged**
4. Enter a short message of what has changed
    * Optionally enter a longer message bellow the short one
5. Click **Commit**
    * Or click **Commit and push** to also push

***

### Checkout
Switch to a branch, tag, or a certain commit
#### Checkout Branch

1. Right click on your project
2. Go to **Team** → **Switch To** then click on the name of the branch you want to switch to
    * If the branch is not there then first do a fetch then go back to **Switch To** then **Other**
    * From there expand **Remote Tracking** then click on the name of the branch that you want to switch to

#### Checkout Tag
**Warning** checking out a tag will result in the project being switched to a detached state in which making changes will not work<br/>
It is recommended to create a new branch if you are making changes or creating anything new

1. Right click on your project
2. Got to **Team** → **Switch To** then Click on **Other**
3. Expand **Tags** then click on the tag that you want to switch to

#### Checkout Commit
**Warning** checking out a Commit will result in the project being switched to a detached state in which making changes will not work<br/>
It is recommended to create a new branch if you are making changes or creating anything new

1. Right Click on your project
2. Go to **Team** then Click on **Show in History**
3. Right Click on the commit that you want to switch to then Click **Checkout**

***

### Branch
Creates a new space with the copy of the of the history from which it is branched from

1. **Checkout** the Branch, Tag, or the Commit that you want to branch from
2. Right Click on you project
3. Go to **Team** → **Switch To** then Click on **New Branch**
4. Give it a name that describes what it is used for then Click Finish

***

### Merge
Merges the history of a branch into another branch

1. **Checkout** the Branch that you want to merge to
2. Right Click on you project
3. Go to **Team** and click on **Merge**

***

### Resolve a Merge Conflict
Merge conflicts happens when changes from both paths overlap<br/>
This can happen when similar changes happen on a branch that has been separated or when two users make a change in the same part of a file simultaneusly
```java
//During a merge conflict

public void randomFunc(){
<<<<<<< HEAD
     //DiffCode
=======
     //SomeCode
>>>>>>> branch 'master' of https://github.com/FRC3571/2016TestBot.git
}
```
The above happens when someone changes `randomFunc()` to contain `//SomeCode` while I am changing it to contain `//DiffCode` and manages to Push before me.<br/>
This is a change that has to be merged manually since git does not know if both pieces of code should be in that function or if only one should be there.
```java
//Resolved merge conflict

public void randomFunc(){
     //DiffCode
     //SomeCode
}
```
In the code above I have decided to keep both pieces of code

1. Resolve conflict
2. **Add** the resolved file
3. **Commit**
4. **Push**

***

### Setup a New Repository
1. Go to the **Repositories** section of your Team or your own Profile
2. Click **New**
3. Enter the **Repository Name** then click **Create Repository**
4. Open your Eclipse Project
5. Right click on the project in the Project Explorer
6. Go to **Team** than click on **Share Project...**
7. Click on **Use or create repository in the parent folder of project**
    * The other option would copy your project folder into another folder with git
8. Click on **your project**
9. Click **Create Repository** then click **Finish**
10. Edit Your **.gitignore** file
    * This file contains the patterns of files and folders that will not be sent to GitHub<br/>
    * This file is located in your Project directory and can be accessed by using the Navigator
        1. Right click on your project
        2. Go to **Show In** → **Navigator**
    * For an FRC Project just copy the **.gitignore** file from one of our old FRC projects
11. **Add** the entire folder
12. Make your first **Commit** and **Push**
    * During the Push you will need to enter the URI of you repository