#include <stdio.h>
#include <string.h>

int main() {
    int n;
    scanf("%d", &n);

    char str[n][1000];

    for(int i = 0; i < n; i++) {
        scanf("%s", str[i]);
    }

    char temp[1000];

    // Sorting
    for(int i = 0; i < n - 1; i++) {
        for(int j = i + 1; j < n; j++) {
            if(strcmp(str[i], str[j]) > 0) {
                strcpy(temp, str[i]);
                strcpy(str[i], str[j]);
                strcpy(str[j], temp);
            }
        }
    }

    // ✅ Print only once AFTER sorting
    for(int i = 0; i < n; i++) {
        printf("%s", str[i]);
        if(i != n - 1)
            printf(" ");
    }

    return 0;
}
