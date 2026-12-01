#include <stdio.h>
#include <stdlib.h>
#include <conio.h>
#include <windows.h>
#include <time.h>

#define WIDTH 20
#define HEIGHT 20

int snakeX[400], snakeY[400];
int length = 3;
int foodX, foodY;
int gameOver = 0;
int score = 0;
int dx = 1, dy = 0;

void generateFood()
{
    int valid;

    do
    {
        valid = 1;
        foodX = rand() % WIDTH;
        foodY = rand() % HEIGHT;

        for(int i = 0; i < length; i++)
        {
            if(snakeX[i] == foodX && snakeY[i] == foodY)
                valid = 0;
        }
    } while(!valid);
}

void draw()
{
    system("cls");

    for(int y = 0; y < HEIGHT + 2; y++)
    {
        for(int x = 0; x < WIDTH + 2; x++)
        {
            if(y == 0 || y == HEIGHT + 1 || x == 0 || x == WIDTH + 1)
                printf("#");
            else if(x - 1 == foodX && y - 1 == foodY)
                printf("*");
            else
            {
                int found = 0;

                for(int i = 0; i < length; i++)
                {
                    if(snakeX[i] == x - 1 && snakeY[i] == y - 1)
                    {
                        printf(i == 0 ? "O" : "o");
                        found = 1;
                        break;
                    }
                }

                if(!found)
                    printf(" ");
            }
        }
        printf("\n");
    }

    printf("Score: %d\n", score);
    printf("Controls: W A S D | Exit: X\n");
}

void input()
{
    if(kbhit())
    {
        char ch = getch();

        if(ch == 'w' || ch == 'W')
        {
            if(dy != 1)
            {
                dx = 0;
                dy = -1;
            }
        }
        else if(ch == 's' || ch == 'S')
        {
            if(dy != -1)
            {
                dx = 0;
                dy = 1;
            }
        }
        else if(ch == 'a' || ch == 'A')
        {
            if(dx != 1)
            {
                dx = -1;
                dy = 0;
            }
        }
        else if(ch == 'd' || ch == 'D')
        {
            if(dx != -1)
            {
                dx = 1;
                dy = 0;
            }
        }
        else if(ch == 'x' || ch == 'X')
        {
            gameOver = 1;
        }
    }
}

void update()
{
    int newX = snakeX[0] + dx;
    int newY = snakeY[0] + dy;

    if(newX < 0 || newX >= WIDTH || newY < 0 || newY >= HEIGHT)
    {
        gameOver = 1;
        return;
    }

    int eat = (newX == foodX && newY == foodY);

    for(int i = 0; i < length - (eat ? 0 : 1); i++)
    {
        if(snakeX[i] == newX && snakeY[i] == newY)
        {
            gameOver = 1;
            return;
        }
    }

    if(eat)
    {
        length++;
        score += 10;
        generateFood();
    }

    for(int i = length - 1; i > 0; i--)
    {
        snakeX[i] = snakeX[i - 1];
        snakeY[i] = snakeY[i - 1];
    }

    snakeX[0] = newX;
    snakeY[0] = newY;
}

int main()
{
    srand(time(NULL));

    snakeX[0] = 5;
    snakeY[0] = 5;
    snakeX[1] = 4;
    snakeY[1] = 5;
    snakeX[2] = 3;
    snakeY[2] = 5;

    generateFood();

    while(!gameOver)
    {
        draw();
        input();
        update();
        Sleep(150);
    }

    draw();
    printf("\nGame Over!\n");
    printf("Final Score: %d\n", score);

    return 0;
}
