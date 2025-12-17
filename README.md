# Smart-habit-tracker-
Smart habit tracker (CSE-AI(
#include <stdio.h>
#include <string.h>
int main() {
    int maximum;
    int mdays=365;
    int n, days;
    printf("Smart Habit Tracker\n");
    printf("enter your maximum habit tracker");
    scanf("%d",&maximum);
    printf("How many habits do you want to track");
    scanf("%d", &n);
    if (n > maximum)
     n = maximum;
    Char habitsname[100];
    int habitrek[100][100];
    int habitstreaks=0;
    int success=0;
    int failure=0;
    printf("For how many days do you want to log your habits\n");
    scanf("%d", &days);
    if (days > mdays) 
    days=mdays;
    for (int i = 1; i <= n; i++) {
        printf("Enter name of habit %d: ",i);
        scanf("%s", habitsname[i]);
        printf("Enter daily record for days (1 = done, 0 = missed)\n", days);
        for (int j =1; j <= days; j++) {
            printf("Day %d:", j);
            scanf("%d", &habitrek[i][j]);
            if(habitrek[i][j]==1){
                success++;
            }
            else
            {
                failure++;
            }
        }
        if(success > failure)
        {
            printf("they are failing in %s",&habitsname[i]);
        }
        for (int j = 0; j < days; j++) {
            if(habitrek[i][j]== 1){
                habitstreaks++;
            }
            }
        }
    printf("\nYour Habit Progress:\n");
    for (int i = 0; i < n; i++) {
        printf("%s:", habitsname[i]);
        for (int j = 0; j < days; j++) {
            if (habitrek[i][j] == 1)
             printf("#");
            else
             printf("-");
        }
        printf(" habit Streak: %d",&habitstreaks);
    }
    return 0;
    }
