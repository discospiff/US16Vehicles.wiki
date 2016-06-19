# PA1: Creating the Structure of a Class
  
## Important Dates and Information

Grade yourself with the Grading Checklist, below, and submit it along with your programming assignment.   This helps me to maximize your partial credit.

Assignment

Write the structure for two programs, each with two classes (.java files). 
The first program... 
•	Create a Java main class called CalculatorRunner. 
o	Find the public static void main method.  
o	Insert a line to print out the phrase “In calculator main” to standard output.
o	Add a method named promptUser()
Hints for Calculator Runner:
1.	 Start NetBeans 
2.	Choose File-New Project
3.	Choose General – Java Application, and then click on the Next button.
4.	The Name and Location dialog box appears.
	Name the project “calculator” (without the quotes).
	In the Project Location folder, choose the directory on your computer where you would like to save your project.
	Under Create Main Class, leave the checkbox checked, and change the name after “calculator.” To “CalculatorRunner” (without quotes.  In other words, instead of the default “calculator.Main”, it should be “calculator.CalculatorRunner”.
	Add one method: public static void promptUser().  

5.	Choose Finish.
6.	The syntax for printing to standard output is System.out.println(“text to print to output”);
•	Create a Java class called LoanCalculator.  
o	Add one method: public void calculate().  
o	Add three instance fields (attributes): balance, rate, and periods. Choose the most appropriate data type.  
o	Add getter and setter methods for each of these attributes.

Hints for LoanCalculator:
1.	Right click on the package named ‘calculator’ on the left side of the NetBeans screen. 
2.	Choose New-Java Class
3.	Enter the name LoanCalculator.
4.	Choose finish.
5.	Add the methods within the class block (between the very first { and very last } ), but not within another method block. Caution: be very careful to match up the open and close curly braces.  There should be one { for every }, and they MUST be in the proper place!
6.	Add the instance fields/attributes.  Be sure to declare these where we declare attributes – within the class block {}, but not within a method block {}.
The second program... 
  
This program mimics the first program.  In the first program, I provided step – by – step instructions.  In this program, I’d like you to reapply those instructions on your own.  
•	Create a new project, named converter.  
•	Create a main class in that project, named ConverterRunner.  
o	In the main method, enter a line to print “In converter main”.
o	Add a static method named promptUser()
•	Create a second class, named Converter.  This does not need to be a main class.
o	It should have one instance field named fahrenheit.
o	It should have a getter and setter method for fahrenheit.
o	Create an attribute and getter and setter method for celsius, 
	In PA2, we will place calculations in these getters and setters to convert Celsius to Fahrenheit and Fahrenheit to Celsius.  We will remove the attribute celsius in PA2, but we need it in our project now so that we can compile.
 
## Grading Checklist

Please submit all of the following to the Assignments tab in NetBeans.  Compress ALL of the following items into one zip file and submit it.
•	This completed grade sheet.

•	Both NetBeans projects.  It will probably be easiest to zip each project separately, and then place both projects into the large file that you will submit.

•	Complete the grading sheet below.  Enter the number of points you believe you have earned out of 10.  Give yourself more than five if you put forth some effort.  Give yourself five points if you did not attempt the item.  If you assign more than five points, but you did not attempt the item, I will change the grade to 0 points.

•	All four classes compile 10 points _____________

•	The main class for the loan calcualtor is named CalculatorRunner.  The other class is named LoanCalculator.  The main class for the converter is named ConverterRunner, and the other class is named Converter. 10 points ________

•	All required methods are present 10 points _____________ 

•	All required variables (instance fields) are present 10 points ____________

•	Variables have appropriate type 10 points ___________

•	Methods have appropriate modifiers 10 points _________

•	Proper use of curly braces and parenthesis 10 points ____________

•	Source code in good form 10 points ________

•	Source code is thoroughly commented 10 points _________

•	LoanCalculator classes are in a package named ‘calculator’, and Converter classes are in a package named ‘converter’ 10 points __________

•	In on time, by due date: _____________

o	Each day late is a 10% penalty.  Any project more than four days late is an automatic “F”.

### Important Dates

The last time to ask a question and receive an answer before the due date is the soft deadline at 9:00 PM.  After that point, I will answer questions on a best-efforts basis, but I cannot guarantee that you will have an answer before the due date.  
There is a 10% penalty for each 24 hour period for projects that are late for any reason.  The late penalty period starts at 9:01 PM on the due date.
See the Blackboard Calendar for soft and hard deadline dates.
