# Tic Tac Toe Documentation

|Thomas King|
|-----------|
|Matthew Williamson|
|s188036|
|IntroC++|

## I. Requirements

### I. 1 Description of Problem

- **Name:** Tic Tac Toe

- **Problem Statement:** Tic Tac Toe is a game in which to people have two different tokens. The goal is to have 3 of your token in a row while alternating turns.

- **Problem Specifications:**
    -  You are to create a program that will allow two players on the same computer to play a game of Tic Tac Toe
    - Tic Tac Toe is a game where two players will alternate placing a token on a 3 by 3 grid.
    - The player to get three of their respective tokens in a row wins.
    - A player's token is determined by their player number.
    - First player is X, second player is O

### I. 2 Input Information

N/A

### I. 3 Output Information

- The application will show a message to the user with instruction on how to play.

- Then the application will prompt the user to enter coordinates to place a token on the board, the process will repeat until their is a winner or a draw.

- The application will then ask the user if they want to play again.

- The game will either restart or the application will end according to the user's response.

### I. 4 User Interface Information

- The user will be prompted whether it is X or O's turn.

- Then the user will choose where they want to place their token

- Then the user will be prompted to enter a (+) or (-) which will either restart the program or end the program.

## II. Design

### II. 1 System Architecture

|int main()|
|----------|

### II. 2 User Interface

![User Interface Gif](https://media.giphy.com/media/1rRs4XItdTkHvK7UEA/giphy.gif)

## III. Source Code

Source.cpp
```cpp

    #include <iostream>

    int main()
    {
	char input = '+';
	
	// This tells you how to play
	std::cout << "Welcome to Tic Tac Toe, this game requires 2 palyers\n";
	std::cout << "The way this game works is you have a 3x3 grid that you play on\n";
	std::cout << "The objective of the game is to match 3 of your tokens in a row \non the gird while the opposing player is trying to do the same\n\n";
	std::cout << "Player 1 is given the tokens of x\n";
	std::cout << "Player 2 is given the tokens of o\n\n";
	
	system("pause");
	system("cls");
	//This is an example of the board
	std::cout << "This is an example of the board you will be playing on...\n\n";
	
	char exampleBoard[3][4] = { { '1', '2', '3', '\n' },{ '4', '5', '6', '\n' },{ '7', '8', '9', '\n' } };
	for (int i = 0; i < 3; i++)
	{
		for (int j = 0; j < 4; j++)
		{
			std::cout << exampleBoard[i][j];
			if (!(exampleBoard[i][j] == exampleBoard[2][3]))
			{
				std::cout << " | ";
			}
		}
	}

	std::cout << "\nThe way you place a token on the board will be by typing in the cooridnates\n";
	std::cout << "The first row is 0, the second row is 1, and the third row is 2\n";
	std::cout << "The first column is 0, the second column is 1, and the third column is 2\n\n";
	std::cout << "For example if you wanted a x where 5 is you would have to type this in\n";
	std::cout << "1 1\n\n";
	system("pause");
	system("cls");

	while (input == '+')
	{
		//Variables
		char board[3][4] = { {' ', ' ', ' ', '\n' }, {' ', ' ', ' ', '\n' }, {' ', ' ', ' ', '\n' } };
		char playerToken;
		int row;
		int column;
		char empty = ' ';
		int turn = 0;

		while (turn < 9)
		{
			//this is the game board
			for (int i = 0; i < 3; i++)
			{
				for (int j = 0; j < 4; j++)
				{
					std::cout << board[i][j];
					if (!(board[i][j] == board[2][3]))
					{
						std::cout << " | ";
					}
				}
			}
			std::cout << std::endl;
			//this decides who's turn it is
			if (turn % 2 == 0)
			{
				playerToken = 'x';
				std::cout << "It's x's turn\n";
				std::cin >> row;
				std::cin >> column;
				std::cout << '\n';
			}
			else
			{
				playerToken = 'o';
				std::cout << "It's o's turn\n";
				std::cin >> row;
				std::cin >> column;
				std::cout << '\n';
			}
			//This preventa double peices
			if (board[row][column] != empty)
			{
				std::cout << "This spot is already taken or does not exist...\n\n";
				system("pause");
				system("cls");
				continue;
			}

			board[row][column] = playerToken;
			//These are the win statments
			if (board[0][0] == 'x' && board[0][1] == 'x' && board[0][2] == 'x')
			{
				system("cls");
				std::cout << "x wins!!!\n\n";
				break;
			}

			if (board[1][0] == 'x' && board[1][1] == 'x' && board[1][2] == 'x')
			{
				system("cls");
				std::cout << "x wins!!!\n\n";
				break;
			}

			if (board[2][0] == 'x' && board[2][1] == 'x' && board[2][2] == 'x')
			{
				system("cls");
				std::cout << "x wins!!!\n\n";
				break;
			}

			if (board[0][0] == 'x' && board[1][0] == 'x' && board[2][0] == 'x')
			{
				system("cls");
				std::cout << "x wins!!!\n\n";
				break;
			}

			if (board[0][1] == 'x' && board[1][1] == 'x' && board[2][1] == 'x')
			{
				system("cls");
				std::cout << "x wins!!!\n\n";
				break;
			}

			if (board[0][2] == 'x' && board[1][2] == 'x' && board[2][2] == 'x')
			{
				system("cls");
				std::cout << "x wins!!!\n\n";
				break;
			}

			if (board[0][0] == 'x' && board[1][1] == 'x' && board[2][2] == 'x')
			{
				system("cls");
				std::cout << "x wins!!!\n\n";
				break;
			}

			if (board[0][2] == 'x' && board[1][1] == 'x' && board[2][0] == 'x')
			{
				system("cls");
				std::cout << "x wins!!!\n\n";
				break;
			}

			if (board[0][0] == 'o' && board[0][1] == 'o' && board[0][2] == 'o')
			{
				system("cls");
				std::cout << "o wins!!!\n\n";
				break;
			}

			if (board[1][0] == 'o' && board[1][1] == 'o' && board[1][2] == 'o')
			{
				system("cls");
				std::cout << "o wins!!!\n\n";
				break;
			}

			if (board[2][0] == 'o' && board[2][1] == 'o' && board[2][2] == 'o')
			{
				system("cls");
				std::cout << "o wins!!!\n\n";
				break;
			}

			if (board[0][0] == 'o' && board[1][0] == 'o' && board[2][0] == 'o')
			{
				system("cls");
				std::cout << "o wins!!!\n\n";
				break;
			}

			if (board[0][1] == 'o' && board[1][1] == 'o' && board[2][1] == 'o')
			{
				system("cls");
				std::cout << "o wins!!!\n\n";
				break;
			}

			if (board[0][2] == 'o' && board[1][2] == 'o' && board[2][2] == 'o')
			{
				system("cls");
				std::cout << "o wins!!!\n\n";
				break;
			}

			if (board[0][0] == 'o' && board[1][1] == 'o' && board[2][2] == 'o')
			{
				system("cls");
				std::cout << "o wins!!!\n\n";
				break;
			}

			if (board[0][2] == 'o' && board[1][1] == 'o' && board[2][0] == 'o')
			{
				system("cls");
				std::cout << "o wins!!!\n\n";
				break;
			}

			system("pause");
			system("cls");
			if (turn == 8)
			{
				for (int i = 0; i < 3; i++)
				{
					for (int j = 0; j < 4; j++)
					{
						std::cout << board[i][j];
						if (!(board[i][j] == board[2][3]))
						{
							std::cout << " | ";
						}
					}
				}
				std::cout << std::endl;
			}

			turn++;
			//This determines a tie
			if (turn == 9)
			{
				std::cout << "You tied\n";
			}

			continue;
		}

		for (int i = 0; i < 3; i++)
		{
			for (int j = 0; j < 4; j++)
			{
				std::cout << board[i][j];
				if (!(board[i][j] == board[2][3]))
				{
					std::cout << " | ";
				}
			}
		}
		std::cout << std::endl;

		system("pause");
		system("cls");

		std::cout << "Enter (+) to play again" << std::endl;
		std::cout << "Enter (-) to end the game" << std::endl;
		std::cin >> input;

		system("cls");
	}

	while (input == '-')
	{
		std::cout << "Thanks for playing!!!" << std::endl;
		system("Pause");
		return 0;
	}
```