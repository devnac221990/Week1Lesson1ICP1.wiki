**Question 1:** State differences between Python 2 and Python 3 version. 


Python 2:
* Python 2 was released in 2000
* The function print in python 2 uses only comma for example: “python”
* If two integers are divided in a python 2 program the result is obtained in integer value
* Here if a Unicode string value is to be saved then python2 requires to define it with “u”
* The syntax used in python 2 is somewhat difficult to understand as compared to python 3
* In terms of backward compatibility python 3 does not have backward compatibility with  python 2
* The older libraries created for python has shown absence of forward compatibility
* It is helpful to work with configuration management tools like puppet, ansible

Python 3:
* Python 3 was released in 2008
* The function print in python 3 uses a parentheses and comma for example: (“python”)
* If two different integers are divided in python 3 the result obtained is a float value
* However in python 3 the default storing of the strings is in Unicode 
* The syntax used in python is very simple and much easier to understand
* The backward compatibility in python 3 when it comes to porting python 2 program to python 3 is never reliable but its not difficult
* The recent developers have been creating libraries which can be used only with python 3
* This version of python supports modern techniques like AI, machine learning and data science



**Program 1:** Input the string “Python” as a list of characters from console, delete at least 2 characters, reverse the resultant string and print it.

Problem Solution

1. Assign a variable the string
2. delete two characters from the string
3. print the string consisting of the remaining characters
4. Reverse the characters in the string and print them in backward order
5. print the result 

Source Code:
t = ("python") # t is assigned the string value of python
print (t)
t = (t[2::])
print (t) #the print command print the result deleting the 2 characters from the string
t = (t[:: -1]) # the command reverses the resultant string by printing it backwards starting from index -1
print (t)

Problem Explanation
The program is written and expected in python version 3.
1. Take a string and assign it to a variable
2. Use a print command to check the input for the variable t
3. After printing the variable the next step is to delete the two characters from the string python, if we start from the first character "p" - it is at index 0 of the string and the character 2 "y" - it is located at index 1 of the string
4. If we type the command where we assign the range to print the characters from index 2 position, the resultant string printed will be "thon". 
5. The string printed consists of characters starting from index 2 till the end of the string. the two characters are removed.
6. the next step is to reverse the display of the characters in the string and print them in backward format
printing "thon" as "noht".
7. To print the characters in the reverse order we need to start the display of characters in the string from index position -1 which starts from n and ends at t.   
8. On execution of this command the printed result will be as follows: "noht" 

Result 
"C:\Users\Devna Chaturvedi\anaconda3\envs\om\python.exe" "C:/Users/Devna Chaturvedi/PycharmProjects/untitled/venv/ICP Assignment 1.py"
python
thon
noht



Process finished with exit code 0


**Program 2: ** Take two numbers from user and perform arithmetic operations on them.

Problem Solution
1. num1 variable is assigned to the int command where the user will give the input number 1
2. num2 variable is assigned to int command to enter number 2
3. After entering the two numbers the add command will be assigned to carryout the summation of 2 numbers
4. The final print command will give the sum of two numbers

Problem Description:
1. The num1 variable will be assigned to display the value of the input integer which will be number 1
2. On entering the command the program will ask the user to enter the first number.
3. this will be followed by entering num2 variable to input 2nd integer value from the user and enter the value.
4. After entering values for num1 and num2, the add function will be assigned to carryout the summation of num1 and num2.
5. the final print command will perform the summation of num1 and num2 which has values entered by the user to give the final result.
6. The final result will be printed which is the summation of two numbers.

Program/source code:
num1 = int(input ("enter first number:")) #input command to get a number from the user
num2 = int(input ("enter second number:")) # second input command to get input number from the user
add = num1 + num2 #to add two numbers after getting input from the user
print ("sum of" , num1 , "and" , num2 , "is:" , add) # this command will add the num1 and num2 recieved from the user

Result:
"C:\Users\Devna Chaturvedi\anaconda3\envs\om\python.exe" "C:/Users/Devna Chaturvedi/PycharmProjects/untitled/venv/ICP Assignment question 3.py"
enter first number:22
enter second number:33
sum of 22 and 33 is: 55

Process finished with exit code 0

**Program 3:** Write a program that accepts a sentence and replace each occurrence of ‘python’ with ‘pythons’ without using regex

Problem Solution
1. A variable is assigned a given string consisting of characters and words.
2. The goal is to replace any given word with another word
3. In the given example the sentence consists of multiple occurrences of the word python which will be replaced by pythons.

Problem Description:
1. a variable d is assigned the string i love playing with python, python is a language, also python are snakes.
2. In the above string, there are multiple occurrences of the word python. 
When we print the variable d the above string is displayed.
3. the next step is to replace the word python in with pythons wherever it occurs in the string.
4. the command replace will replace the word python with pythons at every place in the string.

Program/ Source Code
d = ("i love playing with python, python is a language, also python are snakes")
print (d)
print (d.replace("python","pythons"))# the code will replace python with pythons

Result:

"C:\Users\Devna Chaturvedi\anaconda3\envs\om\python.exe" "C:/Users/Devna Chaturvedi/PycharmProjects/untitled/ICP Assignment 1.1"
i love playing with python, python is a language, also python are snakes
i love playing with pythons, pythons is a language, also pythons are snakes

Process finished with exit code 0

