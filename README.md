# Employee-Database-in-C
#include <stdio.h>


// Define the structure for employee details
struct Employee {
    int id;            // Employee ID
    char name[50];     // Employee Name
    float salary;      // Employee Salary
};


int main() {
    // Declare a variable of type struct Employee
    struct Employee emp;


    // Prompt the user to enter the employee's ID and store it in emp.id
    printf("Enter Employee ID: ");
    scanf("%d", &emp.id);


    // Prompt the user to enter the employee's name and store it in emp.name
    // Note: %s reads a string until a space or newline is encountered
    printf("Enter Employee Name: ");
    scanf("%s", emp.name);


    // Prompt the user to enter the employee's salary and store it in emp.salary
    printf("Enter Employee Salary: ");
    scanf("%f", &emp.salary);


    // Display the employee's details
    printf("\nEmployee Details:\n");


    // Print the employee's ID
    printf("ID: %d\n", emp.id);


    // Print the employee's name
    printf("Name: %s\n", emp.name);


    // Print the employee's salary
    printf("Salary: %.2f\n", emp.salary);


    // Indicate that the program ended successfully
    return 0;
}
