[Project Guide](https://drive.google.com/file/d/1r1oBLk7w5KXnQRBuPmVo0EDNeY_I7EjW/view)

# Glossary
| **Term** | **Definition** |
| -------- | -------------- |
| Custom_Design | |
| Game | |
| Game_Class | |
| Guessed_Letter | |
| Heart_Container | |
| Keyboard | |
| Keyboard_Letter | |
| Letter_Placeholder | |
| Loss_Message | |
| Onscreen_Letter | |
| Phrase | |
| Phrase_Class | |
| Player_Heart | |
| README_File | |
| User_Interface | |

# User Stories
1. As a user, I can guess the letters in a random word, so that I can have fun when I'm alone.
2. As a user, I can use an on-screen keyboard to guess letters, so that I can play one-handed, I guess.
3. As a user, I can use my physical keyboard to guess letters, so that I don't have to use the on-screen version.
4. As a user, I can see the letters I've guessed correctly, so that I know how I'm doing.
5. As a user, I can see the number of attempts I have left, so that I know how many incorrect guesses I have left.
6. As a user, I can start a new game after one ends, so that I don't have to stop playing.

# Functional Requirements

## Priority 1

1. When the user loads the Game, the Game shall select the Phrase.
2. When the Game selects the Phrase, the Game shall display the Letter_Placeholder for each letter in the Phrase.
3. When the Guessed_Letter is in the Phrase, the Game shall replace each Letter_Placeholder corresponding to the Guessed_Letter with the Guessed_Letter.
4. When the Guessed_Letter is not in the Phrase, the Game shall remove one of the Player_Hearts.
5. The Game shall display the Heart_Container on the User_Interface.
6. When the Game begins, the Heart_Container shall contain five Player_Hearts.
7. When the Heart_Container contains no more Player_Hearts, the Game shall display the Loss_Message.
8. The Game shall display the Keyboard on the User_Interface.
9. When the user presses the Onscreen_Letter, the Game shall determine whether the Guessed_Letter is in the Phrase.
10. When the user presses the Onscreen_Letter, the Game shall {disable the Onscreen_Letter} AND {disable the Keyboard_Letter}.

## Priority 2
11. When the user presses the Keyboard_Letter, the Game shall determine whether the Guessed_Letter is in the Phrase.
12. When the user presses the Keyboard_Letter, the Game shall {disable the Keyboard_Letter} AND {disable the Onscreen_Letter}.
13. The Game shall use the Custom_Design.
14. The README_File shall include descriptions of the Custom_Design.

# Constraints
1. The Game shall store manage the Game using the Game_Class.
2. The Game shall manage the Phrase using the Phrase_Class.
