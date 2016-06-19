# Computer Programming 1, Assignment 1, Part 2

See Blackbaord calendar for official due dates.

You may re-use what you started on Programming Assignment 1, Part 1 for this assignment.

## Assignment Description:
1)	Create a project named converter.  In this project, Create a main class, called ConverterRunner, and another class, named Converter.  
2)	The promptUser method of class ConveterRunner should create an object instance of class Converter.  
3)	The promptUser method of class ConverterRunner should prompt the user for two items: a temperature and a letter, either C or F.    To get this information from the user, you can either use the showInputDialog method of the class JOptionPane, or you can use the command line arguments.  Be sure to document your choice in your program's comments.
a.	 Store that number in the instance field named fahrenheit using the setFahrenheit() method of class Converter.  
b.	Create a method named getCelsius().  This method should return the output of this equation:
 	 (fahrenheit – 32)*5.0/9.0
Where temperature is the value of the fahrenheit variable, as set in steps a and b above.  
c.	Add a method to class Converter named setCelsius.  This method should accept a double, and convert the incoming temperature to Fahrenheit.  It should then store that value in the fahrenheit attribute of your temperature object.
i.	 The formula to convert Celsius to Fahrenheit is:	
Fahrenheit = (1.8* Celsius)+32.  

In this formula, Celsius should be the parameter variable from the method, and Fahrenheit should be the attribute of class Converter.

d.	Your Converter class should have one and only one attribute.  I have named it fahrenheit here. If yours is already called something else, like temperature, that’s fine… but make sure you have one, and only one attribute of the class named Converter.

4)	In ConverterRunner, invoke getFahrenheit() on your Converter object, and print the result.
5)	In ConverterRunner, invoke getCelsius() on your Converter object, and print the result.

Hint: To convert a String to a double, do this:
String input = 5.0;
double dblInput = new Double(input);

## Grading Criteria: 
•	Please complete this form and submit it with your project.  .  Enter the number of points you believe you have earned out of 10.  Give yourself more than five if you put forth some effort.  Give yourself five points if you did not attempt the item.  If you assign more than five points, but you did not attempt the item, I will change the grade to 0 points.

### Overall: 
Did something extra, something beyond the minimum requirements stated here: 10 _____  Specifically, what did you do? ______________________________________________
Commented: 10 _____
Assignment 2: 

Calculations are correct and datatypes are converted properly: 10 _____

Class names are correct: 10 _____

Output is correct, and in good form: 10 _____

The program gets two parameters, one number and one letter, from the user, via JOptionPane: 10 _____

The method getCelsius returns the Celsius equivalent of the value in the fahrenheit instance field: 10 _____

Methods getCelsius and getFahrenheit are invoked, and the data returned from those methods are printed to standard output.  __/10

### Additional Deductions: 

Code not in good form (sloppy, bad spelling, etc.): up to -10 

Late: -10% at the beginning each 24 hour period, starting promptly at 6:30 PM on the due date. 

Copying someone else's work: F for the entire quarter. 
NO credit will be given for assignments more than four days late. 
