#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct User {
    char name[50];
    char sex;
};

int main() {
    struct User* users = NULL;
    int userCount = 0;
    int maleCount = 0, femaleCount = 0;
    char choice;

    printf("=== Welcome to User Registration System ===\n");

    do {
        printf("Do you want to register? (Y/N): ");
        scanf(" %c", &choice);
        getchar();

        if (choice == 'Y' || choice == 'y') {
            printf("\n--- User Registration ---\n");

            char name[50];
            char sex = 'U';
            char maleAnswer, femaleAnswer;

            printf("Input name: ");
            fgets(name, sizeof(name), stdin);
            size_t len = strlen(name);
            if (len > 0 && name[len - 1] == '\n') {
                name[len - 1] = '\0';
            }

            printf("Is sex male? (Y/N): ");
            scanf(" %c", &maleAnswer);
            getchar();

            if (maleAnswer == 'Y' || maleAnswer == 'y') {
                sex = 'M';
                maleCount++;
            } else {
                printf("Is sex female? (Y/N): ");
                scanf(" %c", &femaleAnswer);
                getchar();

                if (femaleAnswer == 'Y' || femaleAnswer == 'y') {
                    sex = 'F';
                    femaleCount++;
                } else {
                    printf("Sex not identified. Registration skipped.\n\n");
                }
            }

            if (sex == 'M' || sex == 'F') {
                struct User* temp = realloc(users, (userCount + 1) * sizeof(struct User));
                if (temp == NULL) {
                    printf("Memory allocation failed!\n");
                    free(users);
                    return 1;
                }
                users = temp;

                strcpy(users[userCount].name, name);
                users[userCount].sex = sex;

                userCount++;
                printf("\n--- Registration Successful ---\n\n");
            }

        } else if (choice == 'N' || choice == 'n') {
            printf("\nExiting registration...\n");
            break;
        } else {
            printf("\nInvalid choice! Please enter Y or N.\n");
        }

    } while (1);

    printf("\n=== Registration Summary ===\n");
    printf("Total Users Registered: %d\n", userCount);
    printf("Total Males: %d\n", maleCount);
    printf("Total Females: %d\n", femaleCount);

    if (userCount >= 500) {
        printf("\nThe seminar can be held ✅\n");
    } else {
        printf("\nThe seminar cannot be held ❌\n");
    }

    free(users);

    return 0;
}
