# waste-segregation-

#include <stdio.h>

int main()
{
    int choice;

    printf("WASTE SEGREGATION SYSTEM\n");
    printf("------------------------\n");

    printf("1. Wet Waste\n");
    printf("2. Dry Waste\n");
    printf("3. Metal Waste\n");
    printf("4. Plastic Waste\n");

    printf("\nEnter your waste type: ");
    scanf("%d", &choice);

    if (choice == 1)
    {
        printf("Wet waste goes to Wet Waste Bin.");
    }
    else if (choice == 2)
    {
        printf("Dry waste goes to Dry Waste Bin.");
    }
    else if (choice == 3)
    {
        printf("Metal waste goes to Metal Waste Bin.");
    }
    else if (choice == 4)
    {
        printf("Plastic waste goes to Plastic Waste Bin.");
    }
    else
    {
        printf("Invalid choice!");
    }

    return 0;
}
