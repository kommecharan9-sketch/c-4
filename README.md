# c-4
write a c progarm to take marks of 6 subjects in integers and find the total,average in float.
#include <stdio.h>
int main() {
    float eng, phy, chem, math, comp, beee;
    float total, average, percentage;
    /*input marks of all five subjects */
    printf("enter marks of six subjects : \n");
    scanf("%f%f%f%f%f%f", &eng, &phy, &chem, &math, &comp, &beee);
    /* calculate total, average and percentage */
    total = eng + phy + chem + math + comp + beee;
    average = total / 6.0;
    percentage = (total / 600.0) * 100;
    /* print all result */
    printf("total marks = %.2f\n", total);
 printf("average marks = %.2f\n", average);
  printf("percentage = %.2f\n", percentage);
    return 0;
}
