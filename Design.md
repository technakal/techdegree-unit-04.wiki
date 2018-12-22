# Classes

## Game Class

```js
class Game {
  constructor() {
    this.missed = 0; // tracks missed guesses
    this.phrases = [] // an array of Phrase objects to be used in the game. letters and spaces only.
    this.activePhrase = null; // begins as null. set to the current phrase at the start of the game.
  } 

  startGame() {
    // hides the start screen overlay
    // calls getRandomPhrase();
    // sets the activePhrase property.
    // displays the Phrase_Placeholder on the UI by triggering the addPhraseToDisplay() method on the activePhrase.
  }

  getRandomPhrase() {
    // randomly selects a phrase from the phrases array and returns it.
  }

  handleInteraction(event) {
    // handles key input
    // checks if key matches letter in activePhrase.checkLetter(key)
    // disables the key
    // if key in activePhrase
      // adds 'chosen' class to event.target
      // call activePhrase.showMatchedLetter(key)
      // call checkForWin()
        // if win
          // call gameOver(win)
    // if not
      // adds 'wrong' class to event.target
      // call removeLife()
  }

  removeLife() {
    // replaces one of the liveHeart.png images with a lostHeart.png image
    // increases the missed property
    // if missed == 5
      // call gameOver(lose)
  }

  checkForWin() {
    // checks if the player has revealed all letters in the Phrase
  }

  gameOver(outcome) {
    // displays the start screen overlay
    // if outcome == win
      // displays Win_Message
      // sets overlay class to win
    // else
      // displays Loss_Message
      // sets overlay class to lose
  }
}
```

## Phrase Class

```js
class Phrase {
  constructor(phrase) {
    this.phrase = phrase.toLowerCase(); // contains the randomly selected phrase.
  }
  
  addPhraseToDisplay() {
    // adds placeholders for each letter in the phrase to the UI.
    // each letter is an li element
    /* example html:
      <div id="phrase" class="section">
        <ul>
          <li class="hide letter h">h</li>
          <li class="hide letter o">o</li>
          <li class="hide letter w">w</li>
          <li class="space"> </li>
      </div> */
    // each letter must have the class "letter". each space must have the class "space"
    // each letter must have a class corresponding to the letter's value.
  }

  checkLetter(letter) {
    // checks whether the letter is in the phrase.
  }

  showMatchedLetter(letter) {
    // reveals all instances of the letter on the UI.
    // remove hide and add show classes to all elements with the letter
    
  }

}
```

# app.js
* Create an instance of the Game.
* Add event listeners for the start button. Calls Game.startGame()
* Add event listeners to the onscreen keyboard. Calls Game.handleInteraction().
* Add event listeners to the real-life keyboard. Calls Game.handleInteraction().

# Resetting the Game
Once the game is completed, the Start Game button should reset the game.
* Remove all `li` elements.
* Reset the keyboard.
* Reset the Heart_Container.
* Reset the `Game.misses`.

# Colors and Fonts
## Background
### Sunrise
* Sun: #fffcff
* Sunrise yellow: #fffe4b
* Sunrise orange: #fe801c
* Sunrise red: #f0503a
* Sunrise purple: #2c1e48

### Midfield Mountains
* Light purple: #8c6287
* Mid purple: #524a86
* Dark purple: #2c1e48
* Mountain blue: #63529e

### Foreground Set
* Evergreen: #31291e
* Dry grass: #fe801c
* Grass green: #678e3b