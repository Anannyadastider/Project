#include <stdio.h>
#include <ctype.h>

int main() {
    char answer;
    int score = 0;

    printf("===== QUIZ GAME =====\n\n");

    printf("1. Which language is used for system programming?\n");
    printf("A. HTML\nB. C\nC. CSS\nD. SQL\n");
    printf("Enter your answer: ");
    scanf(" %c", &answer);
    answer = toupper(answer);

    if(answer == 'A' || answer == 'B' || answer == 'C' || answer == 'D') {
        if(answer == 'B') {
            printf("Correct answer!\n");
            score++;
        } else {
            printf("Wrong answer!\n");
        }
    } else {
        printf("Invalid answer! Please enter A, B, C or D.\n");
    }

    printf("\n2. Which function is used to display output in C?\n");
    printf("A. scanf()\nB. main()\nC. printf()\nD. get()\n");
    printf("Enter your answer: ");
    scanf(" %c", &answer);
    answer = toupper(answer);

    if(answer == 'A' || answer == 'B' || answer == 'C' || answer == 'D') {
        if(answer == 'C') {
            printf("Correct answer!\n");
            score++;
        } else {
            printf("Wrong answer!\n");
        }
    } else {
        printf("Invalid answer! Please enter A, B, C or D.\n");
    }

    printf("\n3. Which data type stores an integer?\n");
    printf("A. float\nB. char\nC. double\nD. int\n");
    printf("Enter your answer: ");
    scanf(" %c", &answer);
    answer = toupper(answer);

    if(answer == 'A' || answer == 'B' || answer == 'C' || answer == 'D') {
        if(answer == 'D') {
            printf("Correct answer!\n");
            score++;
        } else {
            printf("Wrong answer!\n");
        }
    } else {
        printf("Invalid answer! Please enter A, B, C or D.\n");
    }

    printf("\n4. Which loop executes at least once?\n");
    printf("A. for\nB. while\nC. do-while\nD. None\n");
    printf("Enter your answer: ");
    scanf(" %c", &answer);
    answer = toupper(answer);

    if(answer == 'A' || answer == 'B' || answer == 'C' || answer == 'D') {
        if(answer == 'C') {
            printf("Correct answer!\n");
            score++;
        } else {
            printf("Wrong answer!\n");
        }
    } else {
        printf("Invalid answer! Please enter A, B, C or D.\n");
    }

    printf("\n5. Which symbol is used for modulus in C?\n");
    printf("A. / \nB. %c \nC. * \nD. +\n", '%');
    printf("Enter your answer: ");
    scanf(" %c", &answer);
    answer = toupper(answer);

    if(answer == 'A' || answer == 'B' || answer == 'C' || answer == 'D') {
        if(answer == 'B') {
            printf("Correct answer!\n");
            score++;
        } else {
            printf("Wrong answer!\n");
        }
    } else {
        printf("Invalid answer! Please enter A, B, C or D.\n");
    }

    printf("\n===== QUIZ RESULT =====\n");
    printf("Your score: %d out of 5\n", score);
    printf("Percentage: %.2f%%\n", (score / 5.0) * 100);

    if(score == 5)
        printf("Excellent!\n");
    else if(score >= 3)
        printf("Good job!\n");
    else
        printf("Keep practicing!\n");

    return 0;
}
