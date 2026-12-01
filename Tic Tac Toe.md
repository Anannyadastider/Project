#include <stdio.h>

void display(char board[3][3])
{
    printf("\n");
    for(int i=0; i<3; i++)
    {
        printf(" %c | %c | %c \n", board[i][0], board[i][1], board[i][2]);
        if(i<2)
            printf("---|---|---\n");
    }
}

int checkWinner(char board[3][3])
{
    for(int i=0; i<3; i++)
    {
        if(board[i][0]==board[i][1] && board[i][1]==board[i][2])
            return 1;

        if(board[0][i]==board[1][i] && board[1][i]==board[2][i])
            return 1;
    }

    if(board[0][0]==board[1][1] && board[1][1]==board[2][2])
        return 1;

    if(board[0][2]==board[1][1] && board[1][1]==board[2][0])
        return 1;

    return 0;
}

int main()
{
    char board[3][3]={{'1','2','3'},{'4','5','6'},{'7','8','9'}};
    int choice, row, col, player=1;
    char mark;

    while(1)
    {
        display(board);

        mark = (player==1) ? 'X' : 'O';

        printf("\nPlayer %d (%c), enter position (1-9): ", player, mark);
        scanf("%d", &choice);

        if(choice<1 || choice>9)
        {
            printf("Invalid position!\n");
            continue;
        }

        row=(choice-1)/3;
        col=(choice-1)%3;

        if(board[row][col]=='X' || board[row][col]=='O')
        {
            printf("Position already occupied!\n");
            continue;
        }

        board[row][col]=mark;

        if(checkWinner(board))
        {
            display(board);
            printf("\nPlayer %d wins!\n", player);
            break;
        }

        int full=1;
        for(int i=0; i<3; i++)
        {
            for(int j=0; j<3; j++)
            {
                if(board[i][j]!='X' && board[i][j]!='O')
                    full=0;
            }
        }

        if(full)
        {
            display(board);
            printf("\nGame Draw!\n");
            break;
        }

        player=(player==1) ? 2 : 1;
    }

    return 0;
}
