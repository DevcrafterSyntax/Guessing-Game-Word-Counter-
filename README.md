# Number Guessing Game & Word Counter

A beginner-friendly command-line program built with Python. It includes a number guessing game with levels and scoring, and a word counter that reads a text file and shows word frequency.

## Features

### Number Guessing Game
- Three difficulty levels: Easy (1-50), Medium (1-100), Hard (1-500)
- Random number generation using the `random` module
- Limited attempts (7) with an attempt counter
- "Too high / Too low" hints
- Scoring system: fewer attempts means a higher score
- Session high score tracking

### Word Counter
- Reads any `.txt` file
- Cleans text (lowercase, removes punctuation)
- Shows total words, unique words and number of lines
- Displays the top 10 most frequent words

## Files
- `guessing_game_word_counter.py`: main program
- `sample.txt`: sample text file for testing the word counter

## How to Run
1. Install Python 3
2. Download both files into the same folder
3. Open a terminal in that folder and run:

   python guessing_game_word_counter.py

4. Choose an option from the menu

## Sample Output

Game:

    === Number Guessing Game & Word Counter ===
    1. Play Guessing Game
    2. Word Counter
    3. Exit

Word counter (using sample.txt):

    Total words: 31
    Top 10 most frequent words:
      python: 4
      is: 4
      ...

## Concepts Used
Loops, conditionals, functions, dictionaries, the `random` module, string manipulation, file handling and exception handling.

## Author
[Tumhara Naam]
