# Java Assignment – Book Management System (ArrayList & Exception Handling)

## Overview
This project is a simple Java-based Book Management System that demonstrates the use of:

- ArrayList
- Object-Oriented Programming (OOP)
- Custom Exception Handling

The program allows users to manage a collection of books while ensuring proper validation using user-defined exceptions.

---

##  Features

- Add book details (title, author, genre, price)
- Store books using ArrayList
- Validate:
  - Genre correctness
  - Price validity
- Handle invalid inputs using custom exceptions
- Display book details

---

##  Project Structure

 Java-Assignment-3 │ ├── mainbook.java                # Main driver class ├── book.java                    # Book class (attributes & methods) ├── InvalidGenreException.java   # Custom exception for invalid genre ├── InvalidPriceException.java   # Custom exception for invalid price

---

##  Technologies Used

- Java
- ArrayList (Java Collections Framework)
- Exception Handling (Custom Exceptions)

---

##  How It Works

1. User enters book details
2. Program checks:
   - If genre is valid → else throws InvalidGenreException
   - If price is valid → else throws InvalidPriceException
3. Valid books are added to the list
4. Program displays stored books

---

##  Exception Handling

###  InvalidGenreException
Thrown when:
- The entered genre is not accepted/valid

###  InvalidPriceException
Thrown when:
- Price is negative or invalid

---

## How to Run

1. Compile all files:
   bash    javac *.java    

2. Run the main program:
   bash    java mainbook    

---

##  Learning Outcomes

- Understanding ArrayList operations
- Creating and using custom exceptions
- Applying OOP concepts in Java
- Handling runtime errors effectively

---

##  Author

- Kruti Dixit

---

##  Note

This project is created as part of a Java assignment to demonstrate exception handling and collection usage.

-
