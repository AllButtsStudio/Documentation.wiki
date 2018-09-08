Perforce server address:
```
ec2-52-26-62-27.us-west-2.compute.amazonaws.com:1666
```
---
  
Perforce client download:
```
https://www.perforce.com/downloads/helix-visual-client-p4v
```

---
## Setup
* https://docs.unrealengine.com/en-us/Engine/Basics/SourceControl/Perforce 
 * Note: most users can start at the section labeled "Setting up a Local Workspace"
 * Your workspace should roughly look like this: ![workspace](https://i.imgur.com/0Xt8wWr.png)

---
## Environment Variables
* Add the following to your system environment:
  * P4CONFIG=p4config.txt
  * P4IGNORE=.p4ignore.txt

* Create a p4config.txt file and place it in the root location where you want your code to be stored. For instance, mine is located at c:\UnrealProjects\
  * Add the following lines to the file, making sure to use your own username and client name. Note: "client" is the same as "workspace". You will have one workspace per computer, so this should be different for each machine that you're using.
    ~~~~
    P4PORT=ec2-52-26-62-27.us-west-2.compute.amazonaws.com:1666
    P4USER=Meboes
    P4CLIENT=KevinAlienware2017
    ~~~~