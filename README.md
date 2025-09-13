#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>

#define MAX_WORDS 1000
#define MAX_WORD_LEN 50
#define MAX_INPUT_SIZE 10000

// Structure to hold word and count
typedef struct {
    char word[MAX_WORD_LEN];
    int count;
} WordFreq;

int find_word(WordFreq arr[], int size, const char *word) {
    for(int i = 0; i < size; i++) {
        if(strcmp(arr[i].word, word) == 0)
            return i;
    }
    return -1;
}

void to_lower_str(char *str) {
    for(int i = 0; str[i]; i++) {
        str[i] = tolower(str[i]);
    }
}

int main() {
    char input[MAX_INPUT_SIZE];
    WordFreq word_freqs[MAX_WORDS];
    int word_count = 0;

    printf("Enter a paragraph (end input with a blank line):\n");

    // Read paragraph until a blank line or EOF
    char line[1024];
    input[0] = '\0';
    while(fgets(line, sizeof(line), stdin)) {
        if(strcmp(line, "\n") == 0) break;
        strcat(input, line);
    }

    // Tokenize input by space and punctuation
    const char *delimiters = " ,.-!?\n\t;:\"()[]{}'";
    char *token = strtok(input, delimiters);

    while(token != NULL) {
        to_lower_str(token);

        int idx = find_word(word_freqs, word_count, token);
        if(idx == -1) {
            // New word
            strcpy(word_freqs[word_count].word, token);
            word_freqs[word_count].count = 1;
            word_count++;
            if(word_count >= MAX_WORDS) {
                printf("Exceeded max word limit.\n");
                break;
            }
        } else {
            // Existing word
            word_freqs[idx].count++;
        }

        token = strtok(NULL, delimiters);
    }

    printf("\nWord frequencies:\n");
    for(int i = 0; i < word_count; i++) {
        printf("%s : %d\n", word_freqs[i].word, word_freqs[i].count);
    }

    return 0;
}
