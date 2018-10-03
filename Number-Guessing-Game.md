# Number Guessing Game Documentation

|Thomas King|
|-----------|
|Matthew Williamson|
|s188036|
|IntroC++|

## I. Requirements

### I. 1 Description of Problem

- **Name:** Number Guessing Game

- **Problem Statement:** Number guessing game is supposed to guess the users number by generating a random number. Then the user will tell the computer if their number is higher, lower or equal to the last guess.

- **Problem Specifications:**
    - Create a program that will correctly identify the number a user is thinking.
    - The program will prompt the user to think of a number.
    - Once the user has thought of a number the user must tell the computer to begin guessing.
    - The computer will begin guessing numbers by printing it's guess to the console.
    - After each guess, the user must tell the computer if the guessed number is less than, greater than, or equal to the number the user is thinking.
    - The program will finish when either the computer has guessed the correct number or when the application is forced to quit.

### I. 2 Input Information

N/A

### I. 3 Output Information

- The application will show a message to the user with instruction on how to play.

- Then the application will display the computers guess, and then will prompt the user to enter < (less than), = (equal to), or > (greater than).

- If an invalid response is inputted the program will display an error message and the application will close.

- This process will repeat until the computer guess's the right number.

- Once the number has been guessed a game over message will be displayed and the user is given the choice to end the game or restart the game.

### I. 4 User Interface Information

- The user enters whether or not the answer the computer gives is less than (<), greater than (>), or equal to (=) their number.

- Then the user will be prompted to enter a (+) or (-) which will either restart the program or end the program.

## II. Design

### II. 1 System Architecture

| int main() |
|------------|

### II. 2 User Interface

![User Interface gif](https://media.giphy.com/media/1zgQCNyO6FOD5JtqCt/giphy.gif)

## III. Source Code