#### PURPOSE:
The purpose of this document is to guide new users through the process of integrating GitHub with MATLAB. 

----
#### WHY DO YOU WANT TO DO THIS?
Most or all of the code you will use as a lab member will be written in MATLAB and, if it is used for a published work, ultimately uploaded to a Git repository. Likewise, you will be using standard lab code (e.g., IO functions) that you download from a Git repository in MATLAB. You may need to edit that code if you find a bug or think of a way to improve it. As such, you need to be able to edit/test your code in MATLAB, then upload those edits to GitHub. Integrating GitHub and MATLAB allows you to accomplish this task. 

----
#### STEPS:        
1. Download and install Git for Windows from: https://gitforwindows.org.      
   a. At the prompt for selecting your PATH, choose the install option to **Use git from the command line and also from 3rd-party software**.      
   b. In the section on configuring the line-ending conversions, choose the option **Checkout as-is, commit as-is** to avoid converting any line endings in files.

2. Open MATLAB (or close & restart) and enter the command **!git**.      
   a. If everything worked correctly, usage instructions will appear. If not, an error was likely made in the installation. 

3. Add a **'.gitattributes'** file to your sandbox (local repository folder) that contains the following lines (see demo steps below for step-by-step):           
   >*.mlx -crlf -diff -merge     
      *.mat -crlf -diff -merge     
		*.fig -crlf -diff -merge     
		*.p -crlf -diff -merge     
		*.slx -crlf -diff -merge     
		*.mdl -crlf -diff -merge     
		*.mdlp -crlf -diff -merge     
		*.slxp -crlf -diff -merge     
		*.sldd -crlf -diff -merge     
		*.mexa64 -crlf -diff -merge     
		*.mexw64 -crlf -diff -merge       
		*.mexmaci64 -crlf -diff -merge        
		*.xlsx -crlf -diff -merge      
		*.docx -crlf -diff -merge           
		*.pdf -crlf -diff -merge        
		*.jpg -crlf -diff -merge         
		*.png -crlf -diff -merge            
----
              

#### WALK-THROUGH DEMO:          
1. If you don’t already have a GitHub account, make one at www.github.com

2. Create a new branch from the master repository at: https://github.com/jtrimper/testCode     
   a. Click **'Branch: master'**     
   b. Enter the name ‘testBranch’ in the text box.     
   c. Hit **'Create branch…'**

3. Now go to MATLAB. In the **‘Current Folder’** window within the MATLAB GUI, right click and go to **Source Control>ManageFiles**.      
   a. If you don’t see the **‘Current Folder’** window, click the **‘Home’** tab, then go to **‘Layout’** and select the option to **show ‘Current Folder’**   
  
4. For **‘Source control integration,’** select **‘Git’** from the pulldown menu. 

5. For **‘Repository Path,’** paste in the HTTPS address copied from the green **‘Clone or download’** tab on the GitHub ‘testBranch’ page you were just at a moment ago.

6. For **‘Sandbox,’** select the folder into which you will be downloading the test GitHub repository     
   _a. FYI: Sandbox is another name for the location of the repository branch that you will be editing._ 

7. Hit **‘Retrieve.’**       
   a. Your MATLAB directory should now be the same as the Sandbox directory you entered, and the Current Folder should now contain the contents of the branched repository with little colored markers under the heading ‘Git’ that indicate whether the file is unmodified (green circle), modified from the original download (a blue square), or not under source control (white circle). 

8. Switch away from the master branch. _If you don’t do this, you’ll make changes to the original code rather than the branch code, so there will be no chance to review your changes_.      
   a. Right click in **‘Current Directory’**     
   b. Go to **Source Control>Branches**     
   c. In the **‘Branches’** pull down menu, select **‘refs/remotes/origin/testBranch’**     
   d. Hit **‘Switch’** on the right.      

9. Create a new m file called **‘.gitattributes’** that makes registers your code as binary and guarantees that it doesn’t get corrupted. _**YOU HAVE TO DO THIS TO EVERY REPOSITORY SANDBOX!**_     
   a. At the MATLAB command line, type **‘edit .gitattributes.’** When the prompt comes up telling you there is no such file, hit **‘Yes’** (create it).      
   b. Copy the following lines in verbatim and save the file.      
      >*.mlx -crlf -diff -merge     
      *.mat -crlf -diff -merge     
		*.fig -crlf -diff -merge     
		*.p -crlf -diff -merge     
		*.slx -crlf -diff -merge     
		*.mdl -crlf -diff -merge     
		*.mdlp -crlf -diff -merge     
		*.slxp -crlf -diff -merge     
		*.sldd -crlf -diff -merge     
		*.mexa64 -crlf -diff -merge     
		*.mexw64 -crlf -diff -merge       
		*.mexmaci64 -crlf -diff -merge        
		*.xlsx -crlf -diff -merge      
		*.docx -crlf -diff -merge           
		*.pdf -crlf -diff -merge        
		*.jpg -crlf -diff -merge         
		*.png -crlf -diff -merge    
     
10. Edit the ‘testCode.m’ function.        
    a. Type and enter at the MATLAB command line: **edit testCode**.           
    b. Add a new line (that will actually work) to the function (e.g., add ‘fprintf(‘Here is my new text’) on line 4.            
    c. Save your changes.        
       - Note the green circle in the Current Folder window, next to ‘testCode’ has now become a blue square, indicating the function has been modified.        
 
11. Commit the changes to your Sandbox repository.       
    a. Right click in the **‘Current Folder’** window          
    b. Go to **Source Control>View and Commit Changes**         
    c. Add a comment that explains what you did (e.g., “I added some text”).        
    d. Hit **‘Commit’**

12. Push the change to your branched GitHub repository         
    a. Right click in the **‘Current Folder’** window       
    b. Go to **Source Control>Push**          
    c. Enter your GitHub Username and Password   
       
13. Verify that your ‘testBranch’ repository on the GitHub site has been updated.                  
    a. There should be a yellow text box saying you recently pushed the testBranch repository, as well as a time on the right next to your ‘testCode.m’ that notes when you made an update.            
    b. Now, if you wanted to merge your changes with the master, you would go on to **‘Compare & pull request’** (but you don’t want to do that now because we don’t want to change the master branch for the purposes of this demo!)


_Written by J.B. Trimper - 5/31/2018 [compiled from experience and MathWorks how-to’s]_
