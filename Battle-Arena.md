# Battle Arena Documentation

|Thomas King|
|-----------|
|Matthew Williamson|
|s188036|
|IntroC++|

## I. Requirements

### I. 1 Description of Problem

- **Name:** Battle Arena

- **Problem Statement:** This application should simulate a battle between two opposing forces. They will fight until there is only one winner.

- **Problem Specifications:**
    - A custom class is used to instantiate members of each force
    - The class stores a health variable, in addition to other information
    - The game contains two arrays, each containing instances of the custom class. These arrays make up the opposing forces.
    - During each turn, members of each force must ‘fight’. Upon completion of each turn the members of each force are sorted according to health.
    - When all members of a force have been defeated, a game-over message is displayed.

### I. 2 Input Information

N/A

### I. 3 Output Information

- The application will display the two forces health and power to the console.

- Next they will fight taking away from each others health, they will repeat this process until one force remains.

- Once one force has lost it the simulation will display the winner then the application will close.

### I. 4 User Interface Information

- The user only has to press enter to go through the simulation.

- Once the simulation ends the user will be prompted to play it back again or close the application.

## II. Design

### II. 1 System Architecture

|Class Hero
|-|
|- int mHealth
|- int mPower
|- const char* mName
||
|+ Hero()
|+ void GetName(const char*)
|+ void PrintName()
|+ void Fight(Hero*)
|+ bool IsAlive()
|+ void TakeDamage(int)
|+ int GetHealth()
|+ int GetPower()

|Class Game
|-|
|+ Hero Battle(Hero&, Hero&)

|Class Stack
|-|
|- Hero mData[]
|- int mCount
|+ Hero Top()
|+ bool pop()
|+ bool push(Hero*)
|+ bool isEmpty()
|+ bool isFull()

|int main()
|-|

### II. 2 User Interface

![User Interface](https://media.giphy.com/media/8PaTpmpOa41BHm49Bh/giphy.gif)

### II. 3 Object Information

- Class
	- **Name:** Hero
	- **Description:** This is used to create a Hero
	- **Base Class:** N/A
	- **Class Attributes:**
		- **Name:** mHealth
			- **Description:** Gives the Hero a value for health
			- **Type:** int
			- **Range:**
				- positive integer value
		- **Name:** mPower
			- **Description:** Gives the Hero a value for damage
			- **Type:** int
			- **Range:**
				- Positive integer value
		- **Name:** mName
			- **Description:** Gives the Hero a name
			- **Type:** const char*
			- **Range:**
				- Any characters
				- Any length of characters
	- **Class Operations:**
		- **prototype:** Hero()
			- **Description:** Default constuctor
			- **Pre-Conditions:**
				- Hero is created
			- **Post-Conditions:**
				- mHealth is assigned 100
				- mPower is assigned rand() % 100 + 1
				- mName is assigned new char[255]
			- **Visibility:** Public
		-  **prototype:** GetName(const char*)
			- **Description:** Retrieves mName for use
			- **Pre-Conditions:**
				- Hero is created
			- **Post-Conditions:**
				- mName is assigned const char*
			- **Visibility:** Public
		-  **prototype:** PrintName()
			- **Description:** Prints Hero mName to console
			- **Pre-Conditions:**
				- Hero is created
			- **Post-Conditions:**
				- mName is printed to the console
			- **Visibility:** Public
		-  **prototype:** Fight(Hero*)
			- **Description:** Does Damage to Hero*
			- **Pre-Conditions:**
				- Hero is created
			- **Post-Conditions:**
				- Hero* decrements mHealth by value of mPower 
			- **Visibility:** Public
		- **prototype:** IsAlive()
			- **Description:** Tells if Hero mHealth value is greater than zero
			- **Pre-Conditions:**
				- Hero is created
			- **Post-Conditions:**
				- IsAlive returns mHealth > 0
			- **Visibility:** Public
		-  **prototype:** TakeDamage(int)
			- **Description:** decrements integer value from mHealth
			- **Pre-Conditions:**
				- Hero is created
			- **Post-Conditions:**
				- mHealth decrements by integer value
			- **Visibility:** Public
		-  **prototype:** GetHealth()
			- **Description:** Retrieves mHealth for use
			- **Pre-Conditions:**
				- Hero is created
			- **Post-Conditions:**
				- Returns mHealth
			- **Visibility:** Public
		-  **prototype:** GetPower()
			- **Description:** Retrieves mPower for use
			- **Pre-Conditions:**
				- Hero is created
			- **Post-Conditions:**
				- Returns mPower
			- **Visibility:** Public

- Class
	- **Name:** Game
	- **Description:** This is what the simulation uses to have the Hero types battle
	- **Base Class:** N/A
	- **Class Attributes:** N/A
	- **Class Operations:**
		- **prototype:** Battle(Hero&, Hero&)
			- **Description:** This is how two Hero types will fight
			- **Pre-Conditions:**
				- Two Hero types are created
			- **Post-Conditions:**
				- The Hero types will fight until one of them is dead
			- **Visibility:** Public

- Class
	- **Name:** Stack
	- **Description:** This is puts the Hero types on a "team"
	- **Base Class:** N/A
	- **Class Attributes:**
		- **Name:** mData[]
			- **Description:** Limits the amount of spots on a "team"
			- **Type:** Hero
			- **Range:** A Hero type
		- **Name:** mCount
			- **Description:** This is used to increment through the "team"
			- **Type:** int
			- **Range:** The integer value 0
	- **Class Operations:**
		- **prototype** Top()
			- **Description:** The value at the last index of the Stack
			- **Pre-Conditions:**
				-  Hero is created
				- Stack is created
			- **Post-Conditions:**
			- **Visibility:** public
		- **prototype** pop()
			- **Description:** Takes Hero off the Top of the Stack
			- **Pre-Conditions:**
				-  Hero is created
				- Stack is created
			- **Post-Conditions:**
			- **Visibility:** public
		- **prototype** push(Hero*)
			- **Description:** Puts Hero on the Top of Stack
			- **Pre-Conditions:**
				- Hero is created
				- Stack is created
			- **Post-Conditions:**
			- **Visibility:** public
		- **prototype** isEmpty()
			- **Description:** Tells if the Stack is empty
			- **Pre-Conditions:**
				- Hero is created
				- Stack is created
			- **Post-Conditions:**
				- Stack has no Hero types, which means mData[] has no Hero in it
			- **Visibility:** public
		- **prototype** isFull()
			- **Description:** Tell if the Stack is full
			- **Pre-Conditions:**
				- Hero is created
				- Stack is created
			- **Post-Conditions:**
				- Stack has Max amount of Hero types in it, mData[] has no more space
			- **Visibility:** public

## III. Source Code

Hero.h
```cpp
    #pragma once
    #include <iostream>
    #include <string>
    #include <cstdlib> 
    #include <ctime> 
    #include <string>

    class Hero
    {
    private:
	    int mHealth;
	    int mPower;
	    const char* mName;
    public:
	    Hero();
	    void GetName(const char*);
	    void PrintName();
	    void Fight(Hero*);
	    bool IsAlive();
	    void TakeDamage(int);
	    int GetHealth();
	    int GetPower();
    };
```

Hero.cpp
```cpp
     #include "Hero.h"

    Hero::Hero()
    {
        mHealth = 100;
        mPower = rand() % 100 + 1;
        mName = new char[255];
    }

    void Hero::GetName(const char* name)
    {
        mName = name;
    }

    void Hero::PrintName()
    {
        std::cout << mName;
    }

    void Hero::Fight(Hero* hero)
    {
        hero->TakeDamage(mPower);
    }

    bool Hero::IsAlive()
    {
        return mHealth > 0;
    }

    void Hero::TakeDamage(int amount)
    {
        mHealth -= amount;
    }

    int Hero::GetHealth()
    {
        return mHealth;
    }

    int Hero::GetPower()
    {
    	return mPower;
    }
```

Game.h
```cpp
    #pragma once
    #include "Hero.h"

    class Game
    {
    public:
    	Hero Battle(Hero&, Hero&);
    };
```

Game.cpp
```cpp
#include "Game.h"

Hero Game::Battle(Hero &hero1, Hero &hero2)
{
	hero1.PrintName();
	std::cout << " " << hero1.GetHealth() << " " << hero1.GetPower() << std::endl;
	hero2.PrintName();
	std::cout << " " << hero2.GetHealth() << " " << hero2.GetPower() << std::endl;

	while (hero1.IsAlive() && hero2.IsAlive())
	{
		std::cout << std::endl;
		system("pause");
		std::cout << std::endl;
		if (hero1.IsAlive())
		{
			hero1.Fight(&hero2);
		}
		if (hero2.IsAlive())
		{
			hero2.Fight(&hero1);
		}
		hero1.PrintName();
		std::cout << " " << hero1.GetHealth() << std::endl;
		hero2.PrintName();
		std::cout << " " << hero2.GetHealth() << std::endl;
	}
	if (hero1.IsAlive())
	{
		std::cout << std::endl;
		hero1.PrintName();
		std::cout << " Wins!!!" << std::endl;
		std::cout << "Winning the game for team 1\n";
		std::cout << std::endl;
		return hero1;
	}
	if (hero2.IsAlive())
	{
		std::cout << std::endl;
		hero2.PrintName();
		std::cout << " Wins!!!" << std::endl;
		std::cout << "Winning the game for team 2\n";
		std::cout << std::endl;
		return hero2;
	}
	return Hero();
}
```

Stack.h
```cpp
#include "Game.h"

Hero Game::Battle(Hero &hero1, Hero &hero2)
{
	hero1.PrintName();
	std::cout << " " << hero1.GetHealth() << " " << hero1.GetPower() << std::endl;
	hero2.PrintName();
	std::cout << " " << hero2.GetHealth() << " " << hero2.GetPower() << std::endl;

	while (hero1.IsAlive() && hero2.IsAlive())
	{
		std::cout << std::endl;
		system("pause");
		std::cout << std::endl;
		if (hero1.IsAlive())
		{
			hero1.Fight(&hero2);
		}
		if (hero2.IsAlive())
		{
			hero2.Fight(&hero1);
		}
		hero1.PrintName();
		std::cout << " " << hero1.GetHealth() << std::endl;
		hero2.PrintName();
		std::cout << " " << hero2.GetHealth() << std::endl;
	}
	if (hero1.IsAlive())
	{
		std::cout << std::endl;
		hero1.PrintName();
		std::cout << " Wins!!!" << std::endl;
		std::cout << "Winning the game for team 1\n";
		std::cout << std::endl;
		return hero1;
	}
	if (hero2.IsAlive())
	{
		std::cout << std::endl;
		hero2.PrintName();
		std::cout << " Wins!!!" << std::endl;
		std::cout << "Winning the game for team 2\n";
		std::cout << std::endl;
		return hero2;
	}
	return Hero();
}
```

Stack.cpp
```cpp
#include "Stack.h"
#include "Hero.h"
Hero Stack::Top()
{
	return mData[mCount];
}

bool Stack::pop()
{
	mData[mCount - 1];
	mCount--;
	return true;
}

bool Stack::push(Hero *hero)
{
	mData[mCount] = *hero;
	mCount++;
	return true;
}

bool Stack::isEmpty()
{
	if (mCount == 0)
	{
		return true;
	}
	return false;
}

bool Stack::isFull()
{
	if (mCount == 6)
	{
		return true;
	}
	return false;
}
```

Source.cpp
```cpp
#include "Stack.h"
#include "Hero.h"
#include "Game.h"

int main()
{
	char input = '+';

	std::cout << "Hello user\n" << "The only thing you need to do in order to run this program is to \nsimply do what the program tells you to do when prompted\n";
	system("pause");
	system("cls");

	while (input == '+')
	{
		srand(time(NULL));
		Game* g = new Game();

		Hero* hero1 = new Hero;
		hero1->GetName("Iron Man");

		Hero* hero2 = new Hero;
		hero2->GetName("Captain America");

		Stack* OpposingTeam1 = new Stack;
		OpposingTeam1->push(hero1);

		Stack* OppsoingTeam2 = new Stack;
		OppsoingTeam2->push(hero2);

		while (hero1->IsAlive() && hero2->IsAlive())
			g->Battle(*hero1, *hero2);

		system("Pause");
		system("cls");

		std::cout << "Game Over" << std::endl;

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
}
```