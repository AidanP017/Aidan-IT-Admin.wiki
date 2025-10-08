# Purpose
In this lab, I invoked PowerShell on my Windows Server to create aliases, profiles, and functions for common processes.
***
# Creating an Alias
An alias allows the user to create an alternative way to run a command that would not normally be referred to as the original or an existing command. For example, the ```whoami``` command will return the identity of the user, but you could create an alias with the name **identity** and the value **whoami** which would reference the actual command.

By running the name of the alias in the terminal, you could get the same results as running the regular ```whoami``` command. This process can be very useful for users who are more familiar with the terminology of Linux commands but can not run them by name on Windows.

<img width="983" height="203" alt="image" src="https://github.com/user-attachments/assets/30fceb0f-932c-4dbd-86b9-58e446ff6cf5" />

# Creating a PowerShell Profile
The location of your profile can be found by typing ```$profile```.

In the creation of a new profile, you will need to first run ```test-path $profile``` to verify if a profile already exists. If the command returns **False**, then a new profile can be created by running ```New-Item -Path $profile -Type File -Force```.

You will also need to check your execution policy using ```Get-ExecutionPolicy``` to properly run scripts that are created locally and downloaded with a signature by a trusted publisher. The command ```Set-ExecutionPolicy RemoteSigned``` will lift the "Restricted" status of the policy.

Using the ```alias``` command below, you can check that modifications to your profile have been processed.

<img width="967" height="634" alt="image" src="https://github.com/user-attachments/assets/2f0125cc-a88c-4a5b-9583-4b4c7448b0c6" />

# Creating a Function in PowerShell
Creating a function in PowerShell is helpful for streamlining processes and accomplishing a number of tasks. The function below is one that I created: a function named **Current_Date_And_Time** that returns the current date and time according to the ```Get-Date``` command.

<img width="965" height="569" alt="image" src="https://github.com/user-attachments/assets/ac4df330-0232-464c-bb6c-bdc3ceb04d45" />

# Helpful Resources
1. https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-date?view=powershell-7.5