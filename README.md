1. Program to reverse an array
#include <stdio.h>

int main() {
    int a[] = {1, 2, 3, 4, 5};
    int n = 5;
    int i, temp;

    for(i = 0; i < n/2; i++) {
        temp = a[i];
        a[i] = a[n-1-i];
        a[n-1-i] = temp;
    }

    printf("Reversed array: ");
    for(i = 0; i < n; i++)
        printf("%d ", a[i]);

    return 0;
}

2. Sum all elements in an array
#include <stdio.h>

int main() {
    int a[] = {10, 20, 30, 40, 50};
    int n = 5, sum = 0;

    for(int i = 0; i < n; i++) {
        sum += a[i];
    }

    printf("Sum = %d", sum);
    return 0;
}

3. Find maximum and minimum in an array
#include <stdio.h>

int main() {
    int a[] = {15, 6, 22, 3, 18};
    int n = 5;

    int max = a[0];
    int min = a[0];

    for(int i = 1; i < n; i++) {
        if(a[i] > max)
            max = a[i];
        if(a[i] < min)
            min = a[i];
    }

    printf("Maximum = %d\n", max);
    printf("Minimum = %d\n", min);

    return 0;
}

**4. Difference between for loop and for-each loop

Which loop best suits for accessing arrays and why?**

For loop

Traditional loop in C:

for (i = 0; i < n; i++)


You have full control over the index.

You can modify specific elements using index.

xing mistakes

Example in Java:# asss-4
