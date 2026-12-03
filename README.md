# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"

## COMMAND AND OUTPUT
<img width="600" height="207" alt="image" src="https://github.com/user-attachments/assets/1a6588cc-a7f9-4679-a8b3-e35d5bfb6e91" />


Remove the directory "my-folder"

## COMMAND AND OUTPUT
<img width="542" height="57" alt="image" src="https://github.com/user-attachments/assets/7908fcd3-2e99-4c09-9c5f-fbeaea8963ed" />


Create the file Rose.txt

## COMMAND AND OUTPUT
<img width="700" height="352" alt="image" src="https://github.com/user-attachments/assets/77769e3d-5425-4a82-b7f4-36a2c2d5ffcb" />


Create the file hello.txt using echo and redirection

## COMMAND AND OUTPUT

<img width="777" height="131" alt="image" src="https://github.com/user-attachments/assets/5d3467b7-ddd5-4e5e-80e1-4b4429806bdd" />


Copy the file hello.txt into the file hello1.txt

## COMMAND AND OUTPUT


<img width="705" height="77" alt="image" src="https://github.com/user-attachments/assets/d9d8d0f6-9bee-46f7-b7c2-ab4e8c6b07fd" />

Remove the file hello1.txt

## COMMAND AND OUTPUT

<img width="548" height="42" alt="image" src="https://github.com/user-attachments/assets/a8f42319-6063-4165-8467-4b09d7dbcf06" />



List out the file hello1.txt in the current directory

## COMMAND AND OUTPUT

<img width="615" height="185" alt="image" src="https://github.com/user-attachments/assets/15ce9e03-af2f-4660-9f8d-4f841c02eb95" />


List out all the associated file extensions 


## COMMAND AND OUTPUT


<img width="708" height="871" alt="image" src="https://github.com/user-attachments/assets/eb50d58d-8074-4699-8429-317f81f14deb" />



Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT

<img width="682" height="225" alt="image" src="https://github.com/user-attachments/assets/a51e675f-f8e6-4c56-8528-d4e53a2928c8" />


## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".





## OUTPUT


<img width="465" height="87" alt="image" src="https://github.com/user-attachments/assets/44cdd6d4-89a8-43c5-8931-9f06ac9d6d24" />



Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.



## OUTPUT

<img width="550" height="200" alt="image" src="https://github.com/user-attachments/assets/d13c0feb-a2b2-4b71-9570-c74fbdccba2d" />



Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.




## OUTPUT


<img width="472" height="161" alt="image" src="https://github.com/user-attachments/assets/73b7e587-c582-4f7a-9d21-3c6d2aaaac3f" />




Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## OUTPUT

<img width="755" height="110" alt="image" src="https://github.com/user-attachments/assets/18a60e7a-1b9e-457e-8f51-0d1b8055681e" />

Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.


## OUTPUT

<img width="846" height="722" alt="image" src="https://github.com/user-attachments/assets/e3316362-bd0f-45fe-bc6f-ba2e4adfcd4d" />


# RESULT:
The commands/batch files are executed successfully.

