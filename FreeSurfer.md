**Author:** Andrew Janson  
**Date:** 3/21/2016

####First Follow:  
[SCI Network Access](https://github.com/ajanson/Personal/wiki/SCI-Network-Access)

####Detaching From the Shell
FreeSurfer takes a long time to run and you do not want to leave your computer on and connected to the terminal the whole time. If you close the connection without doing this any processes you were running will terminate. This is all done using the PuTTY shell.

* After navigating to your user directory type `screen` into the terminal. This will launch a new screen inside the terminal.
* Now do all of your work and start running processes (found below).
* When you want to detach from this screen press `Ctrl+a+d` (all 3 at the same time). You are now detached and can close the terminal and your computer without cancelling the processes running.
* When you log back in to the terminal through putty you can type `screen -r` to reattach to the screen.
* You can continue your work like you never left.
* When you want to terminate the screen itself, type `exit`, sometimes this must be done multiple times                  until you see a message that says the screen is terminating.

###Using FreeSurfer
The first thing you need to do is to run the **'SetUpFreeSurfer.csh'** script to set all of the environment variables. If you reattach to a screen you do not need to redo this step, but whenever you start a new session you need to.

'SetUpFreeSurfer.csh' can be found at: **<root>/usr/sci/Linux64/freesurfer/**  
* Copy this file to your user directory  
* You now need to modify two lines in this script  

1. Change: `setenv FREESURFER_HOME /usr/local/freesurfer/stable5`  
       to: `setenv FREESURFER_HOME //usr/sci/Linux64/freesurfer`

2. Change: `setenv SUBJECTS_DIR $FREESURFER_HOME/subjects`  
       to: `setenv SUBJECTS_DIR //home/sci/username`

3. Save the file and in WinSCP, right click on the file, go to properties and make sure you have execute permissions.

####Run the Setup File
1. If you haven't typed `screen` yet now is the time to do it
2. First type `csh` into the command line
3. Then type `source SetupFreeSurfer.csh`, an output should appear listing the environment variables

####Add a Patient and Data
* You must place the .nii file in your user directory
* To add a new patient with this file type:
                   `recon-all -s patientName -i /Full/Path/To/nii`  
Example: `recon-all -s p1 -i /home/sci/ajanson/FreeSurfer/MyImage.nii`  
* A folder with name p1 will be created in the SUBJECTS_DIR

####Run auto-recon Steps on the Patient
* Now that you have patient data you can run the processing pipeline

* To run the first step type:  `recon-all -s patientName -autorecon1`  
Example: `recon-all -s p1 -autorecon1`

* This will take some time, you can now detach with `Ctrl+a+d` and come back later

* Once 1 is complete, to run the second step type: `recon-all -s patientName -autorecon2`  
Example: `recon-all -s p1 -autorecon2`

* This will take even longer, you can now detach with `Ctrl+a+d` and come back later

* Once 2 is complete, to run the third step type: `recon-all -s patientName -autorecon3`  
Example: `recon-all -s p1 -autorecon3`

* Refer to the DevTable to see what each step in the pipeline is doing   
[FreeSurfer DevTable](https://surfer.nmr.mgh.harvard.edu/fswiki/ReconAllDevTable)

####Where is the Data?
For a specific patient (p1 in the examples above) all generated data is stored under that patients folder. If you set everything up correctly this folder should be in your user directory.  
* Volume data is stored in: **/patientName/mri/**  
* Surface data is stored in: **/patientName/surf/**

####Convert Volumes out of FreeSurfer .mgz
In the /patientName/mri/ directory type: `mri_convert filename.mgz myNewFile.nii`  
This will convert the .mgz to a .nii that you can copy to your local machine for later use
