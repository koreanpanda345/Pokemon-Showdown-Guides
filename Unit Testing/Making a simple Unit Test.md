```js
'use strict';

const assert = require('./../../assert');
const common = require('./../../common');

let battle;

describe('[Ability/Move/Item/Function Name]', () => {
    afterEach(() => {
        battle.destroy();
    });

    it('[what it should be doing]', () => {
        // Setup the battle.
        battle = common.createBattle([[
            // Player 1
            { species: '[any pokemon]', ability: '[any ability]', moves: ['[move 1]']},
        ], [
            // Player 2
            { species: '[any pokemon]', ability: '[any ability]', moves: ['[move 1]']},
        ]]);

        // Setup for the test
        // ...
        // You can figure out how to do that yourself. I will add some examples of ones in this folder for you to learn.

        // Assert the data.
        // Check the Other Markdown file called Assert Methods to learn which methods to use for this.
    });
});
```