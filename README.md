
#include <stdio.h>

#define R "\033[0m"
#define G "\033[1;32m"
#define C "\033[1;36m"
#define Y "\033[1;33m"
#define P "\033[1;35m"
#define RED "\033[1;31m"

struct Book {
    int id, issued;
    char name[40], author[40];
};

int main() {
    struct Book b[50];
    int n = 0, ch, id, i, found;

    do {
        printf(C "\n========== LIBRARY ==========\n" R);
        printf(G "1. Add Book\n" R);
        printf(C "2. Display Books\n" R);
        printf(Y "3. Search Book\n" R);
        printf(P "4. Issue Book\n" R);
        printf(G "5. Return Book\n" R);
        printf(RED "6. Exit\n" R);

        printf(Y "\nEnter choice: " R);
        scanf("%d", &ch);

        switch(ch) {

            case 1:
                if(n >= 50) {
                    printf(RED "Library Full!\n" R);
                    break;
                }

                printf("Book ID: ");
                scanf("%d", &b[n].id);

                printf("Book Name: ");
                scanf(" %39[^\n]", b[n].name);

                printf("Author: ");
                scanf(" %39[^\n]", b[n].author);

                b[n].issued = 0;
                n++;

                printf(G "Book Added Successfully!\n" R);
                break;

            case 2:
                if(n == 0) {
                    printf(RED "No Books Available!\n" R);
                }

                for(i = 0; i < n; i++) {
                    printf(C "\nID: %d\n" R, b[i].id);
                    printf("Name: %s\n", b[i].name);
                    printf("Author: %s\n", b[i].author);
                    printf("Status: %s\n",
                    b[i].issued ? "Issued" : "Available");
                }
                break;

            case 3:
                printf("Enter Book ID: ");
                scanf("%d", &id);
                found = 0;

                for(i = 0; i < n; i++) {
                    if(b[i].id == id) {
                        printf(G "Book Found: %s\n" R, b[i].name);
                        found = 1;
                        break;
                    }
                }

                if(!found)
                    printf(RED "Book Not Found!\n" R);
                break;

            case 4:
                printf("Enter Book ID: ");
                scanf("%d", &id);
                found = 0;

                for(i = 0; i < n; i++) {
                    if(b[i].id == id) {
                        found = 1;
                        if(!b[i].issued) {
                            b[i].issued = 1;
                            printf(G "Book Issued!\n" R);
                        } else {
                            printf(RED "Already Issued!\n" R);
                        }
                        break;
                    }
                }

                if(!found)
                    printf(RED "Book Not Found!\n" R);
                break;

            case 5:
                printf("Enter Book ID: ");
                scanf("%d", &id);
                found = 0;

                for(i = 0; i < n; i++) {
                    if(b[i].id == id) {
                        found = 1;
                        if(b[i].issued) {
                            b[i].issued = 0;
                            printf(G "Book Returned!\n" R);
                        } else {
                            printf(Y "Book Not Issued!\n" R);
                        }
                        break;
                    }
                }

                if(!found)
                    printf(RED "Book Not Found!\n" R);
                break;

            case 6:
                printf(P "Thank You! Visit Again!\n" R);
                break;

            default:
                printf(RED "Invalid Choice!\n" R);
        }

    } while(ch != 6);

    return 0;
}

