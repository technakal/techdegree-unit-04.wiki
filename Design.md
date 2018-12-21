# Classes

## Game Class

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
  }

}
```