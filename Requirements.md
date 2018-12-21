# Glossary
| **Term** | **Definition** |
| -------- | -------------- |
| | |

# User Stories
1. As a user, I can guess the letters in a random word, so that I can have fun when I'm alone.
2. As a user, I can use an on-screen keyboard to guess letters, so that I can play one-handed, I guess.
3. As a user, I can see the letters I've guessed correctly, so that I know how I'm doing.
4. As a user, I can see the number of attempts I have left, so that I know how many incorrect guesses I have left.
5. As a user, I can start a new game after one ends, so that I don't have to stop playing.

# Functional Requirements

1. When the user loads the Game, the Game shall select the Word.
2. When the Game selects the Word, the Game shall display the Letter_Placeholder for each letter in the Word.
3. When the Guessed_Letter is in the Word, the Game shall replace each Letter_Placeholder corresponding to the Guessed_Letter with the Guessed_Letter.
4. When the Guessed_Letter is not in the Word, the Game shall remove one of the Player_Hearts.
5. The Game shall display the Heart_Container on the User_Interface.
6. When the Game begins, the Heart_Container shall contain five Hearts.
7. When the Heart_Container contains no more Hearts, the Game shall display the Loss_Message.
8. The Game shall display the Keyboard on the User_Interface.
9. When the user presses the Keyboard_Letter, the Game shall determine whether the Guessed_Letter is in the Word.
10. When the Keyboard_Letter is pressed, the Game shall disable the Keyboard_Letter.

# Constraints
1. The Game shall store manage the Game using the Game_Class.
2. The Game shall manage the Word using the Phrase_Class.
