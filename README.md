#include <stdio.h>
#include <string.h>

#define MAX 100   // Maximum number of accounts

// Structure for storing account details
struct Bank {
    int acc_no;
    char name[50];
    float balance;
};

struct Bank accounts[MAX];
int count = 0;     // To track total accounts

// Function prototypes
void createAccount();
void depositMoney();
void withdrawMoney();
void checkBalance();
void displayAllAccounts();

int main() {
    int choice;

  printf("\n===== MINI BANKING SYSTEM =====\n");

   while (1) {
        printf("\n1. Create Account");
        printf("\n2. Deposit Money");
        printf("\n3. Withdraw Money");
        printf("\n4. Check Balance");
        printf("\n5. Display All Accounts");
        printf("\n6. Exit");
        printf("\nEnter your choice: ");
        scanf("%d", &choice);

   switch (choice) {
            case 1: createAccount(); break;
            case 2: depositMoney(); break;
            case 3: withdrawMoney(); break;
            case 4: checkBalance(); break;
            case 5: displayAllAccounts(); break;
            case 6: 
                printf("\nThank you for using Mini Banking System!\n");
                return 0;
            default:
                printf("\nInvalid choice! Try again.\n");
        }
    }

   return 0;
}

// Function to create new account
void createAccount() {
    if (count >= MAX) {
        printf("\nBank is full! Cannot create more accounts.\n");
        return;
    }

   printf("\nEnter Account Number: ");
    scanf("%d", &accounts[count].acc_no);
    
  printf("Enter Account Holder Name: ");
    scanf("%s", accounts[count].name);

   printf("Enter Initial Balance: ");
    scanf("%f", &accounts[count].balance);

   count++;
    printf("\nAccount created successfully!\n");
}

// Function to deposit money
void depositMoney() {
    int acc, i;
    float amount;
    
   printf("\nEnter Account Number: ");
    scanf("%d", &acc);

   for (i = 0; i < count; i++) {
        if (accounts[i].acc_no == acc) {
            printf("Enter amount to deposit: ");
            scanf("%f", &amount);

   accounts[i].balance += amount;
            printf("\nAmount Deposited Successfully!\n");
            return;
        }
    }

   printf("\nAccount not found!\n");
}

// Function to withdraw money
void withdrawMoney() {
    int acc, i;
    float amount;

  printf("\nEnter Account Number: ");
    scanf("%d", &acc);

   for (i = 0; i < count; i++) {
        if (accounts[i].acc_no == acc) {
            printf("Enter amount to withdraw: ");
            scanf("%f", &amount);

  if (amount > accounts[i].balance) {
                printf("\nInsufficient balance!\n");
            } else {
                accounts[i].balance -= amount;
                printf("\nWithdrawal Successful!\n");
            }
            return;
        }
    }

  printf("\nAccount not found!\n");
}

// Function to check balance
void checkBalance() {
    int acc, i;

 printf("\nEnter Account Number: ");
    scanf("%d", &acc);

 for (i = 0; i < count; i++) {
        if (accounts[i].acc_no == acc) {
            printf("\nAccount Holder: %s", accounts[i].name);
            printf("\nCurrent Balance: %.2f\n", accounts[i].balance);
            return;
        }
    }

 printf("\nAccount not found!\n");
}

// Function to display all accounts
void displayAllAccounts() {
    int i;

  if (count == 0) {
        printf("\nNo accounts available.\n");
        return;
    }

   printf("\n===== All Accounts =====\n");
    for (i = 0; i < count; i++) {
        printf("\nAccount Number : %d", accounts[i].acc_no);
        printf("\nName           : %s", accounts[i].name);
        printf("\nBalance        : %.2f\n", accounts[i].balance);
    }
}
