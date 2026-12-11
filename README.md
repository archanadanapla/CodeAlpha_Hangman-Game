# CodeAlpha_Hangman-Game
Text-based Hangman game built in Python for the CodeAlpha internship. Randomly picks from 5 predefined words, lets players guess one letter at a time with up to 6 wrong guesses, and uses random, while loops, if-else, strings, and list
import random

# 1. Small list of 5 predefined words
WORDS = ["python", "hangman", "variable", "function", "terminal"]
MAX_INCORRECT_GUESSES = 6


def play_hangman():
    secret_word = random.choice(WORDS)
    guessed_letters = []
    incorrect_guesses = 0

    print("=== Welcome to Hangman ===")
    print(f"Guess the word one letter at a time. You have {MAX_INCORRECT_GUESSES} incorrect guesses.\n")

    while incorrect_guesses < MAX_INCORRECT_GUESSES:
        # Build display string (e.g., "_ y _ h o n")
        display_word = " ".join(
            letter if letter in guessed_letters else "_" for letter in secret_word
        )
        print(f"Word: {display_word}")
        print(f"Incorrect guesses left: {MAX_INCORRECT_GUESSES - incorrect_guesses}")
        if guessed_letters:
            print(f"Guessed letters: {', '.join(sorted(guessed_letters))}")

        # Check win condition
        if all(letter in guessed_letters for letter in secret_word):
            print(f"\nCongratulations! You guessed the word: '{secret_word}'")
            return

        guess = input("Enter a single letter: ").strip().lower()

        # Basic input validation
        if len(guess) != 1 or not guess.isalpha():
            print("Please enter a single alphabetical letter.\n")
            continue

        if guess in guessed_letters:
            print(f"You already guessed '{guess}'. Try another letter.\n")
            continue

        guessed_letters.append(guess)

        if guess in secret_word:
            print(f"Good job! '{guess}' is in the word.\n")
        else:
            incorrect_guesses += 1
            print(f"Sorry, '{guess}' is not in the word.\n")

    print(f"Game over! You ran out of guesses. The word was '{secret_word}'.")


if __name__ == "__main__":
    play_hangman()
