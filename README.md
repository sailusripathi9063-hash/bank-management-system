# bank-management-system

#include <stdio.h>

struct Bank {
    int accno;
    char name[30];
    float balance;
};

int main() {
    struct Bank b;
    int choice;
    float amount;

    printf("Enter Account Number: ");
    scanf("%d", &b.accno);

    printf("Enter Name: ");
    scanf("%29s", b.name);

    b.balance = 1000;

    do {
        printf("\n--- BANKING SYSTEM ---\n");
        printf("1. Deposit\n");
        printf("2. Withdraw\n");
        printf("3. Check Balance\n");
        printf("4. Exit\n");
        printf("Enter Choice: ");
        scanf("%d", &choice);

        switch(choice) {
            case 1:
                printf("Enter Amount: ");
                scanf("%f", &amount);

                if(amount > 0) {
                    b.balance += amount;
                    printf("Deposit Successful!\n");
                } else {
                    printf("Invalid Amount!\n");
                }
                break;

            case 2:
                printf("Enter Amount: ");
                scanf("%f", &amount);

                if(amount > 0 && amount <= b.balance) {
                    b.balance -= amount;
                    printf("Withdrawal Successful!\n");
                } else {
                    printf("Insufficient Balance or Invalid Amount!\n");
                }
                break;

            case 3:
                printf("Account Number: %d\n", b.accno);
                printf("Name: %s\n", b.name);
                printf("Balance: Rs. %.2f\n", b.balance);
                break;

            case 4:
                printf("Thank You!\n");
                break;

            default:
                printf("Invalid Choice!\n");
        }

    } while(choice != 4);

    return 0;
}
