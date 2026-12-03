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

<img width="600" height="207" alt="Screenshot 2026-12-03 084834" src="https://github.com/user-attachments/assets/3d8f9f00-ed81-4bdd-afe2-82a5693e7140" />

Remove the directory "my-folder"

## COMMAND AND OUTPUT
<img width="542" height="57" alt="Screenshot 2026-12-03 084854" src="https://github.com/user-attachments/assets/ad99d758-7daf-4c94-91d0-fd6f15071b18" />


Create the file Rose.txt

## COMMAND AND OUTPUT
<img width="700" height="352" alt="Screenshot 2026-12-03 084914" src="https://github.com/user-attachments/assets/dfa9a3c0-d767-4f6b-b374-4b3b415d6421" />


Create the file hello.txt using echo and redirection

## COMMAND AND OUTPUT

<img width="777" height="131" alt="Screenshot 2026-12-03 084940" src="https://github.com/user-attachments/assets/b5ff7ae4-ba9d-47f8-ad69-9fc389d7c6cc" />


Copy the file hello.txt into the file hello1.txt

## COMMAND AND OUTPUT

<img width="705" height="77" alt="Screenshot 2026-12-03 085018" src="https://github.com/user-attachments/assets/4b85aa05-23e8-434b-b694-d6db203a4fe9" />


Remove the file hello1.txt

## COMMAND AND OUTPUT

<img width="548" height="42" alt="Screenshot 2026-12-03 085446" src="https://github.com/user-attachments/assets/56da064b-9772-4834-995a-5dba4ce4a8b9" />


List out the file hello1.txt in the current directory

## COMMAND AND OUTPUT

<img width="615" height="185" alt="Screenshot 2026-12-03 085504" src="https://github.com/user-attachments/assets/c3d0cff5-2041-4482-b94d-f2d0bf671477" />

List out all the associated file extensions 

## COMMAND AND OUTPUT

<img width="708" height="871" alt="Screenshot 2026-12-03 085556" src="https://github.com/user-attachments/assets/81fb903d-14ca-4b8f-9074-f14479dd8977" />

Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT


<img width="682" height="225" alt="Screenshot 2026-12-03 085412" src="https://github.com/user-attachments/assets/7761e0c1-fb51-4ca0-8735-5dc7b9ed7829" />

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".





## OUTPUT
<img width="465" height="87" alt="Screenshot 2026-12-03 085654" src="https://github.com/user-attachments/assets/70cbb4a9-7738-4f91-b0e7-10c113ce53f3" />



Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.



## OUTPUT

<img width="550" height="200" alt="Screenshot 2026-12-03 085726" src="https://github.com/user-attachments/assets/19de238a-6e56-4e2f-8fcf-c35804fbb86f" />



Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.




## OUTPUT

<img width="472" height="161" alt="Screenshot 2026-12-03 085752" src="https://github.com/user-attachments/assets/cf5e67e8-cad1-45b3-921e-0cf4da57e8c9" />



Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## OUTPUT
<img width="755" height="110" alt="Screenshot 2026-12-03 085910" src="https://github.com/user-attachments/assets/a7759d11-ef95-452a-846e-cf6d12285d54" />


Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.


## OUTPUT

<img width="846" height="722" alt="Screenshot 2026-12-03 085952" src="https://github.com/user-attachments/assets/70a83946-ce11-4b75-9246-24fc43c0041c" />


# RESULT:
The commands/batch files are executed successfully.

