# Windows basic commands batchscript
Ex08-Windows-basic-commands-batchscript

### DEVELOPER: ADITHYA NM
### REG NO: 212225040011

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

## Step 1:
Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 
## Step 2:
Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
## Step 3:
Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations



### 1. COMMAND AND OUTPUT
Create a directory named "my-folder"

<img width="737" height="72" alt="image" src="https://github.com/user-attachments/assets/94cd140b-32ac-489b-b134-725ffd371c05" />



### 2. COMMAND AND OUTPUT
Remove the directory "my-folder"

<img width="767" height="72" alt="image" src="https://github.com/user-attachments/assets/6f5f5c53-4500-46fd-aeb1-e95d8b3e92fe" />



### 3. COMMAND AND OUTPUT
Create the file Rose.txt

<img width="740" height="197" alt="image" src="https://github.com/user-attachments/assets/dcb6e86d-60ec-48ef-9c5d-07d0d746589d" />



### 4. COMMAND AND OUTPUT
Create the file hello.txt using echo and redirection

<img width="866" height="120" alt="image" src="https://github.com/user-attachments/assets/d458596f-8074-4413-85d4-1eb4d7640310" />



### 5. COMMAND AND OUTPUT
Copy the file hello.txt into the file hello1.txt

<img width="762" height="70" alt="image" src="https://github.com/user-attachments/assets/6b757aae-7d3d-4020-a02b-1a526fe32d6a" />



### 6. COMMAND AND OUTPUT
Remove the file hello1.txt

<img width="651" height="92" alt="image" src="https://github.com/user-attachments/assets/194bf67e-019f-45ff-843e-21b9268fc71b" />



### 7. COMMAND AND OUTPUT
List out the file hello1.txt in the current directory

<img width="727" height="137" alt="image" src="https://github.com/user-attachments/assets/e06066e0-12c3-42a3-8c1c-0eb17484f3de" />



### 8. COMMAND AND OUTPUT
List out all the associated file extensions 

<img width="667" height="831" alt="image" src="https://github.com/user-attachments/assets/a908556a-5220-41bc-ba0a-b229af1a9370" />



### 9. COMMAND AND OUTPUT
Compare the file hello.txt and rose.txt

<img width="740" height="220" alt="image" src="https://github.com/user-attachments/assets/d6a4324b-1267-4363-a6d2-783a13e7687a" />



## Exercise 2: Advanced Batch Scripting

### 1. 
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".
### OUTPUT
<img width="812" height="175" alt="image" src="https://github.com/user-attachments/assets/d3dfa679-8e30-4ca6-9f22-436d8c69358d" />



## 2. 
Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.
### OUTPUT
<img width="905" height="445" alt="image" src="https://github.com/user-attachments/assets/3bfbc5da-5229-4b6c-9868-a40147791532" />



## 3.
Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.
### OUTPUT
<img width="825" height="316" alt="image" src="https://github.com/user-attachments/assets/4953fa44-b9a5-457b-a1d7-5a1d3259b58e" />



## 4.
Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.
Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):
### OUTPUT
<img width="832" height="646" alt="image" src="https://github.com/user-attachments/assets/78099e8c-2adb-4f2b-931b-d08f828a09af" />



## 5.
Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.
### OUTPUT
<img width="920" height="557" alt="image" src="https://github.com/user-attachments/assets/a570b164-47f4-4ffe-be05-f80af6953623" />



# RESULT:
The commands/batch files are executed successfully.

