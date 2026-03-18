#include <stdio.h>
#include <stdlib.h>

struct Student {
    char name[50];
    int rollNo;
    char usn[20];
};

int main() {
    int n = 4; // number of team members

    struct Student *team;

    // Dynamic memory allocation
    team = (struct Student *)malloc(n * sizeof(struct Student));

    // Hardcoded data (based on your image)
    // You can also modify to take input from user

    // Member 1
    snprintf(team[0].name, 50, "Shrigouri Bennur");
    team[0].rollNo = 731;
    snprintf(team[0].usn, 20, "01FE25BCS455");

    // Member 2
    snprintf(team[1].name, 50, "Sangeetha");
    team[1].rollNo = 721;
    snprintf(team[1].usn, 20, "01FE25BCS445");

    // Member 3
    snprintf(team[2].name, 50, "Likhith");
    team[2].rollNo = 733;
    snprintf(team[2].usn, 20, "01FE25BCS457");

    // Member 4
    snprintf(team[3].name, 50, "Tanmay");
    team[3].rollNo = 747;
    snprintf(team[3].usn, 20, "01FE25BCS472");

    // Display output
    printf("\nTeam-1 Details:\n");
    printf("---------------------------------------------\n");
    printf("%-25s %-10s %-15s\n", "Name", "Roll No", "USN");
    printf("---------------------------------------------\n");

    for(int i = 0; i < n; i++) {
        printf("%-25s %-10d %-15s\n",
               team[i].name,
               team[i].rollNo,
               team[i].usn);
    }

    free(team); // free memory

    return 0;
}