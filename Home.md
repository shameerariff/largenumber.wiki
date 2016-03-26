# Welcome to the largenumber wiki!
In Computers the biggest challenge is processing the numbers which is greater than 32 or 64 bits. The operation or processing of these large numbers are not possible. So we created a solution of breaking the number into fragments as good as the data packets and process it as per our requirements. This can be easily achieved by integrating the **largenumber** functions to your programs. Your program can be written in any programming language, but it can be easily integrated. Lets us take an example of Java, In Java it can be easily achieved by using the native call method. The various functions and its operations are given below.


**Scan_Number(char variable[]);**
The Scan Number function will get the user input from the command line and store it in a custom variable. The custom variable is nothing but any user defined variable. If the input is valid it will return 0 otherwise it will return NULL. In simple NULL indicates invalid.

Example: 

int ret = Scan_Number("variable1");

Here this function will get the user input and store it in a variable "variable1" and returns the input status to the variable ret. If ret is 0 then input is valid else invalid input.


**Store_Number(char sign,int * value, int size, char variable[]);**
The Store Number function is used to store the user defined values to a variable. The char sign is used to indicate that this number is positive or negative ie 1 for negative and 0 for positive. The value is an array of variable which will be split into single digits. The final variable is the name of the variable in which we need to store the data.

Example:

int ret = Store_Number('1',&value[0], 25, "variable1");

Here this function will get the data from the integer array value and store it in variable1. The 25 is the length of the number. It will return 0 if success.


**Copy_Number(char variable1[],char variable2[]);**

The Copy Number function is used to copy the values from one variable to another variable. Here the data in the variable2 will be stored into variable1. If the variable1 is not created already it will automatically create and store it in variable1 and return 0. If the variable2 was not available or not created or unassigned it will return NULL.  

Example:

int ret = Copy_Number("variable1","variable2");

Here value in variable2 will be copied to the variable1 and return 0 if success.



**Print_Number(char variable[]);**
The Print Number function is used to print the result on the screen. This function will return 0 if valid otherwise it will return NULL.

Example:

int ret = Print_Number("variable1");

Here this function will print the value of the variable1 and it will return 0, if variable1 is not used or unassigned it will not print the value and return NULL.

