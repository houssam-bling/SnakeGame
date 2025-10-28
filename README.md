#include <iostream>
using namespace std;

enum PlayerDirection { Up = 1, Down = 2, Right = 3, Left = 4 };

int RandomNumbers(int from, int to)
{
	int number = 0;
	return number = rand() % (to - from + 1) + from;
}
void RestScreen() 
{
	system("cls");
}
char InputPlayer() 
{
	char Keyboard;


	cout << "What Direction you Want To Go : ";

	cin >> Keyboard;

	return Keyboard;
}

void RandomPositionToApple(int ApplePosition[2])
{
	ApplePosition[0] = RandomNumbers(1, 9);
	ApplePosition[1] = RandomNumbers(1, 9);
}
void PlayerCollionToAplle(int ApplePosition[2], int PlayerLocation[2],int &score)
{
	if (ApplePosition[0] == PlayerLocation[0] && ApplePosition[1] == PlayerLocation[1]) 
	{
		RandomPositionToApple(ApplePosition);
		score += 1;
	}
}
void TranslatePlayerInput(int PlayerLocation[2],PlayerDirection &Direction)
{
	char key = InputPlayer();
	if (key == 'z' || key == 'Z')
	{
		Direction = PlayerDirection::Up;
	}
	else if(key == 's' || key == 'S')
	{
		Direction = PlayerDirection::Down;
	}
	else if (key == 'd' || key == 'D')
	{
		Direction = PlayerDirection::Right;
	}
	else if (key == 'a' || key == 'A')
	{
		Direction = PlayerDirection::Left;
	}
	else
	{
		Direction = PlayerDirection::Up;
	}
}
void ChangePlayerPosition(PlayerDirection& Direction,int PlayerLocation[2])
{
	switch (Direction)
	{
	case PlayerDirection::Up:
		PlayerLocation[0] -= 1;
		break;
	case PlayerDirection::Down:
		PlayerLocation[0] += 1;
		break;
	case PlayerDirection::Right:
		PlayerLocation[1] += 1;
		break;
	case PlayerDirection::Left:
		PlayerLocation[1] -= 1;
		break;
	}
}

void ReadBackGround(int BackGround[10][10],int PlayerLocation[2], int ApplePosition[2])
{
	for (int i = 0; i < 10; i++) 
	{
		for (int j = 0; j < 10; j++)
		{
			if (i == PlayerLocation[0] && j == PlayerLocation[1])
			{
				BackGround[i][j] = 1;
			}
			else
			{
				if (i == ApplePosition[0] && j == ApplePosition[1])
				{
					BackGround[i][j] = 4;
				}
				else
				{
					BackGround[i][j] = 0;
				}
			}


		}
	}
}
void PrintBackGround(int BackGround[10][10],int score)
{
	cout << "                             The Game             "<<endl;
	cout << "__________________________________________________" << endl;
	for (int i = 0; i < 10; i++)
	{
		for (int j = 0; j < 10; j++)
		{
			cout << BackGround[i][j];
		}
		cout << endl;
	}
	cout << "__________________________________________________" << endl;
	cout <<"The Score is : " << score<<endl;
}
void PrintFrame() 
{
	static int PlayerPosition[2] = { 0,0 };
	static int ApplePosition[2] = { 5,5 };
	static int score = 0;
	int BackGround[10][10] = { {0,0,0},{0,0,0},{0,0,0} };
	PlayerDirection Direction;

	ReadBackGround(BackGround, PlayerPosition,ApplePosition);
	PrintBackGround(BackGround,score);
	TranslatePlayerInput(PlayerPosition, Direction);
	ChangePlayerPosition(Direction, PlayerPosition);
	PlayerCollionToAplle(ApplePosition, PlayerPosition,score);
}


void PlayGame()
{
	bool is_he_want_conten = true;
	while (is_he_want_conten)
	{
		PrintFrame();
		RestScreen();
	}
}

int main()
{
	PlayGame();
}

