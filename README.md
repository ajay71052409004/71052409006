/* feedback_system.c
   Student Feedback Tracking System using linked lists
   Compile: gcc -o feedback feedback_system.c
   Run: ./feedback
*/

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define COURSE_LEN 32
#define COMMENT_LEN 256

typedef struct Feedback {
    int studentId;
    char course[COURSE_LEN];
    int rating;                // 1-5
    char comment[COMMENT_LEN];
    struct Feedback *next;
} Feedback;

/* Utility: create a new node */
Feedback *create_node(int sid, const char *course, int rating, const char *comment) {
    Feedback *node = (Feedback *)malloc(sizeof(Feedback));
    if (!node) {
        fprintf(stderr, "Memory allocation failed\n");
        exit(EXIT_FAILURE);
    }
    node->studentId = sid;
    strncpy(node->course, course, COURSE_LEN - 1);
    node->course[COURSE_LEN - 1] = '\0';
    node->rating = rating;
    strncpy(node->comment, comment, COMMENT_LEN - 1);
    node->comment[COMMENT_LEN - 1] = '\0';
    node->next = NULL;
    return node;
}

/* Add new feedback at the end */
void add_feedback(Feedback **head) {
    int sid;
    char course[COURSE_LEN];
    int rating;
    char comment[COMMENT_LEN];

    printf("Enter Student ID (integer): ");
    if (scanf("%d", &sid) != 1) {
        printf("Invalid Student ID. Aborting add.\n");
        while (getchar() != '\n');
        return;
    }
    while (getchar() != '\n'); // flush newline

    printf("Enter Course Code (max %d chars): ", COURSE_LEN - 1);
    if (!fgets(course, sizeof(course), stdin)) return;
    course[strcspn(course, "\n")] = '\0';

    printf("Enter Rating (1-5): ");
    if (scanf("%d", &rating) != 1 || rating < 1 || rating > 5) {
        printf("Invalid rating. Must be 1..5. Aborting add.\n");
        while (getchar() != '\n');
        return;
    }
    while (getchar() != '\n'); // flush newline

    printf("Enter Comments (max %d chars): ", COMMENT_LEN - 1);
    if (!fgets(comment, sizeof(comment), stdin)) return;
    comment[strcspn(comment, "\n")] = '\0';

    Feedback *node = create_node(sid, course, rating, comment);
    if (*head == NULL) {
        *head = node;
    } else {
        Feedback *cur = *head;
        while (cur->next) cur = cur->next;
        cur->next = node;
    }
    printf("Feedback added.\n");
}

/* Print a single node */
void print_node(const Feedback *f) {
    printf("Student ID: %d | Course: %s | Rating: %d\n  Comment: %s\n",
           f->studentId, f->course, f->rating, f->comment);
}

/* Display all feedbacks */
void display_all(const Feedback *head) {
    if (!head) {
        printf("No feedback entries.\n");
        return;
    }
    const Feedback *cur = head;
    int idx = 1;
    while (cur) {
        printf("--- Entry %d ---\n", idx++);
        print_node(cur);
        cur = cur->next;
    }
}

/* Search by course code */
void search_by_course(const Feedback *head) {
    char course[COURSE_LEN];
    printf("Enter Course Code to search: ");
    while (getchar() != '\n'); // ensure flush from previous input
    if (!fgets(course, sizeof(course), stdin)) return;
    course[strcspn(course, "\n")] = '\0';

    const Feedback *cur = head;
    int found = 0;
    while (cur) {
        if (strcasecmp(cur->course, course) == 0) {
            if (!found) printf("Matches for course '%s':\n", course);
            print_node(cur);
            found++;
        }
        cur = cur->next;
    }
    if (!found) printf("No feedback found for course '%s'.\n", course);
}

/* Search by student ID */
void search_by_student(const Feedback *head) {
    int sid;
    printf("Enter Student ID to search: ");
    if (scanf("%d", &sid) != 1) {
        printf("Invalid Student ID.\n");
        while (getchar() != '\n');
        return;
    }
    const Feedback *cur = head;
    int found = 0;
    while (cur) {
        if (cur->studentId == sid) {
            if (!found) printf("Matches for student ID %d:\n", sid);
            print_node(cur);
            found++;
        }
        cur = cur->next;
    }
    if (!found) printf("No feedback found for student ID %d.\n", sid);
}

/* Average rating per course */
void average_rating_for_course(const Feedback *head) {
    char course[COURSE_LEN];
    printf("Enter Course Code to compute average rating: ");
    while (getchar() != '\n'); // flush
    if (!fgets(course, sizeof(course), stdin)) return;
    course[strcspn(course, "\n")] = '\0';

    const Feedback *cur = head;
    int sum = 0, count = 0;
    while (cur) {
        if (strcasecmp(cur->course, course) == 0) {
            sum += cur->rating;
            count++;
        }
        cur = cur->next;
    }
    if (count == 0) {
        printf("No feedback for course '%s'.\n", course);
    } else {
        double avg = (double)sum / count;
        printf("Course '%s' -> Average Rating: %.2f (%d entries)\n", course, avg, count);
    }
}

/* Reverse display WITHOUT modifying list (recursion) */
void print_reverse_rec(const Feedback *node) {
    if (!node) return;
    print_reverse_rec(node->next);
    print_node(node);
}
void reverse_display_without_modifying(const Feedback *head) {
    if (!head) {
        printf("No feedback entries.\n");
        return;
    }
    printf("Displaying feedback in reverse order (without changing list):\n");
    print_reverse_rec(head);
}

/* Reverse the linked list IN-PLACE and return new head */
Feedback *reverse_inplace(Feedback *head) {
    Feedback *prev = NULL;
    Feedback *cur = head;
    while (cur) {
        Feedback *nxt = cur->next;
        cur->next = prev;
        prev = cur;
        cur = nxt;
    }
    return prev;
}

/* Clone list (deep copy) */
Feedback *clone_list(const Feedback *head) {
    if (!head) return NULL;
    Feedback *new_head = NULL;
    Feedback *tail = NULL;
    const Feedback *cur = head;
    while (cur) {
        Feedback *node = create_node(cur->studentId, cur->course, cur->rating, cur->comment);
        if (!new_head) {
            new_head = node;
            tail = node;
        } else {
            tail->next = node;
            tail = node;
        }
        cur = cur->next;
    }
    return new_head;
}

/* Save list to file for reporting */
void save_list_to_file(const Feedback *head, const char *filename) {
    FILE *f = fopen(filename, "w");
    if (!f) {
        printf("Could not open '%s' for writing.\n", filename);
        return;
    }
    const Feedback *cur = head;
    int idx = 1;
    while (cur) {
        fprintf(f, "Entry %d\n", idx++);
        fprintf(f, "Student ID: %d\nCourse: %s\nRating: %d\nComment: %s\n\n",
                cur->studentId, cur->course, cur->rating, cur->comment);
        cur = cur->next;
    }
    fclose(f);
    printf("Report saved to '%s'.\n", filename);
}

/* Free list */
void free_list(Feedback *head) {
    while (head) {
        Feedback *tmp = head;
        head = head->next;
        free(tmp);
    }
}

/* Menu driver */
int main(void) {
    Feedback *head = NULL;
    Feedback *cloned = NULL;
    int choice;

    while (1) {
        printf("\n=== Student Feedback Tracking ===\n");
        printf("1. Add new feedback\n");
        printf("2. Display all feedback\n");
        printf("3. Search by course\n");
        printf("4. Search by student ID\n");
        printf("5. Average rating for a course\n");
        printf("6. Display feedback in reverse (without modifying list)\n");
        printf("7. Reverse the list in-place (and display)\n");
        printf("8. Clone feedback list for reporting\n");
        printf("9. Save cloned list to file (report.txt)\n");
        printf("10. Free cloned list\n");
        printf("0. Exit\n");
        printf("Choose an option: ");
        if (scanf("%d", &choice) != 1) {
            printf("Invalid input. Exiting.\n");
            break;
        }

        switch (choice) {
            case 1: add_feedback(&head); break;
            case 2: display_all(head); break;
            case 3: search_by_course(head); break;
            case 4: search_by_student(head); break;
            case 5: average_rating_for_course(head); break;
            case 6: reverse_display_without_modifying(head); break;
            case 7:
                head = reverse_inplace(head);
                printf("List reversed in-place. Current list (reversed):\n");
                display_all(head);
                break;
            case 8:
                if (cloned) {
                    free_list(cloned);
                    cloned = NULL;
                }
                cloned = clone_list(head);
                if (cloned) printf("Cloned current feedback list into memory (use option 9 to save).\n");
                else printf("Original list empty; nothing cloned.\n");
                break;
            case 9:
                if (!cloned) {
                    printf("No cloned list present. Choose option 8 first.\n");
                } else {
                    save_list_to_file(cloned, "report.txt");
                }
                break;
            case 10:
                if (cloned) {
                    free_list(cloned);
                    cloned = NULL;
                    printf("Cloned list freed from memory.\n");
                } else printf("No cloned list to free.\n");
                break;
            case 0:
                free_list(head);
                free_list(cloned);
                printf("Goodbye!\n");
                return 0;
            default:
                printf("Invalid choice. Try again.\n");
        }
    }

    /* cleanup on unexpected exit */
    free_list(head);
    free_list(cloned);
    return 0;
}
