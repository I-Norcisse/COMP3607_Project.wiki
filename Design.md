# Design patterns:

## Strategy

![](https://github.com/I-Norcisse/COMP3607_Project/blob/main/Project%20Docs/pic1.png)

The strategy pattern in this project was utilized in the code as shown in the snippet of the class diagram above. It was used to define a family of formatting algorithms and to make the use of these algorithms interchangeably. 

The interface typically used in the strategy design pattern, used in the code is the FormatStrategy class and it has one method to be inherited which is format().

![](https://github.com/I-Norcisse/COMP3607_Project/blob/main/Project%20Docs/pic2.png)

The classes that implements the FormatStrategy are the CopyFileFormatStrategy and the RenameFileFormatStrategy.

### CopyFileFormatStrategy

![](https://github.com/I-Norcisse/COMP3607_Project/blob/main/Project%20Docs/pic3.png)

### RenameFileFormatStrategy

![](https://github.com/I-Norcisse/COMP3607_Project/blob/main/Project%20Docs/pic4.png)

The client is the Formatter class:

![](https://github.com/I-Norcisse/COMP3607_Project/blob/main/Project%20Docs/pic5.png)

![](https://github.com/I-Norcisse/COMP3607_Project/blob/main/Project%20Docs/pic6.png)

![](https://github.com/I-Norcisse/COMP3607_Project/blob/main/Project%20Docs/pic7.png)

The benefits of using the strategy pattern in this project is the interchangeability, meaning that one can use the CopyFileFormatStrategy for one instance and use the RenameFileFormatStrategy in another, this provides some flexibility when writing code, and the open and closed principle is utilized when using this pattern.

## Template

![](https://github.com/I-Norcisse/COMP3607_Project/blob/main/Project%20Docs/pic8.png)

The template design pattern was utilized in the code as shown in the class diagram snippet above. The abstract superclass that is typically used for the template design pattern is the FileSearch class. 

![](https://github.com/I-Norcisse/COMP3607_Project/blob/main/Project%20Docs/pic9.png)

There are two classes that extends the FileSearch class, these are the CSV and AssignmentFile classes. These classes both inherited the extract method from the FileSearch class.


### CSV

![](https://github.com/I-Norcisse/COMP3607_Project/blob/main/Project%20Docs/pic10.png)

### AssignmentFile

![](https://github.com/I-Norcisse/COMP3607_Project/blob/main/Project%20Docs/pic11.png)

The client is the ProjectFile class.

![](https://github.com/I-Norcisse/COMP3607_Project/blob/main/Project%20Docs/pic12.png)


Template was used because both the CSV and AssignmentFile classes contained methods that are almost identical but slightly different. Template is a simple pattern to implement, which is an advantage, another advantage of using this pattern is that the code is open for extension, in essence we can extend the code to be able to implement the extract method for a variety of file types, but it is closed for modification.

# Conformance to SOLID: 

Single responsibility principle states that a class should have one reason to change, meaning a class should have one job. When refactoring the code from the original version this principle was considered leading to all the classes only having one responsibility as far as possible.
Open and close principle states that entities should be open for extension but closed for modification, this principle can be seen where the strategy and template design patterns were implemented.

# Class Diagram:
![](https://github.com/I-Norcisse/COMP3607_Project/blob/main/Project%20Docs/Class%20Diagram4.jpg)