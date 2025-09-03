Assignment Prompt: 

Step 1: Set up your files
Create a party-plan directory in your home directory and add the following files. Try to do it all at once; i.e., on one line, pressing enter only once.

posters.txt
readme1.txt
readme2.txt
readme3.txt
readme4.txt
party-invitations.txt
secret-handshake.txt


Step 2: Set file permissions
Use a combination of file permission settings and file ownership settings to change the file permissions and ownership according to the table below.

File	Permissions scenario
posters.txt	Everyone can read this file, but only your group can write to it.
readme1.txt	
Change the permission set of readme1.txt so that only the user (owner) can read, write and execute it. Use absolute/numeric mode.

readme2.txt	Change the permission set of readme2.txt so that any user can read it, the group can read/write to it and the user (owner) can read/write/execute it. Use absolute mode
readme3.txt	
Change the permission set of readme3.txt so that only the user (owner) can read, write, and execute it. Use symbolic mode using u, g, or o options.

readme4.txt	
Change the permission set of readme4.txt so that any user can read it, the group can read/write to it and the user (owner) can read/write/execute it. Use symbolic mode using u, g, or o options.

party-invitations.txt	Nobody outside the students group should have any access to this.
When you’re done, take a screenshot of the ls -l output in the party-plan directory and paste it into your Word doc.

Step 3:
Run the command sudo su root and interpret the results.
Run the command apt-get update (without sudo) and interpret the results.
Run the command sudo apt-get update and interpret the results.
Answer the following questions
In a word document (or discussion thread, see below) answer the following questions:

Did you get the single-line version of step 1? If so, what is it?
In step 2, why did you not need to set any execute privileges?
Do a little research on what that application (apt) does. Should you, as a regular user, really be able to run apt-get update? Defend your answer.
