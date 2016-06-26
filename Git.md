Overview:
---------
To learn what git is and the long version of these instructions look here: [Git Documentation](https://git-scm.com/doc)
  
This will be a reference guide how to configure git as well as basic commands for common scenarios

Assumptions:
------------
+ You are using a Linux based operating system
+ You have already installed Git

Procedure:
----------
  + ####Configuration
    Git comes with a tool called `git config` that can be used to configure options specific to your current development system.

    + List your current configuration settings

     `git config --list`

    + Configure your identity which will be included in each of your commits for only your user:

     ***Note:*** global option makes it specific to your current system user, without the option will make the info specific to the current repository.
     
     `git config --global user.name "John Doe"` 

     `git config --global user.email johndoe@example.com`
    
  + ####Cloning
    Used to clone down an existing repository such as this one.
  + ####Pull
  
  + ####Status
  
  + ####Add
  
  + ####Commit
  
  + ####Push
  
  + ####Revert
  
  + ####Branch
  
  + ####Checkout