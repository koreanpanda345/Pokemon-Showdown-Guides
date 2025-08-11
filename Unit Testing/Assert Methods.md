# Assert Methods
The following is all of the methods you can use when making unit tests.

## assert.bound
Checks to make sure that a value is in fact within a range.

Example:
```js
assert.bounded(3, [1, 5], `3 is not in the range`); // Output: True - PASS
assert.bounded(3, [4, 6], `3 is not in the range`); // Output: 3 is not in the range - FAIL
```

## assert.atLeast
Checks to make sure that a value does exceed the threshold.

Example:
```js
assert.atLeast(3, 2, '3 does not meet the threshold'); // Output: True - PASS
assert.atLeast(3, 4, '3 does not meet the threshold'); // Output: 3 does not meet the threshold - FAILED
```

## assert.atMost
Checks to make sure that a value does not exceed the threshold.

Example:
```js
assert.atMost(3, 4, '3 went over the threshold'); // Output: True - PASS
assert.atMost(3, 2, '3 went over the threshold'); // Output: 3 went over the threshold - FAIL
```

## assert.legalTeam
Checks to make sure a team is legal.

Example:
```js
assert.legalTeam([{species: 'cinccino', ability: 'Aura Break', moves: ['Roar of Time']}], 'gen9ou', 'Does not Pass'); // Output: Does not Pass - FAIL
```
## assert.species
Checks to see if the pokemon is the species expected.

Example:
```js
const cinccino = Dex.species.get('cinccino');
const bulbasaur = Dex.species.get('bulbasaur');

assert.species(cinccino, bulbasaur, 'Are not the same'); // Output: Are not the same - FAIL
```

## assert.fainted
Checks to see if the pokemon has fainted.

Example:
```js
const cinccino = battle.p1.active[0];
cinccino.damage(cinccino.maxHp); // Damages cinccino to the point of fainting.
assert.fainted(cinccino, 'Still alive'); // Output: True - PASS
```

## assert.fullHP
Checks to see if the pokemon is at full HP.

Example:
```js
const cinccino = battle.p1.active[0];
assert.fullHP(cinccino, 'Is not at full HP'); // Output: True - PASS
```

## assert.hasAbility
Checks to see if a pokemon has the ability.

Example:
```js
battle.createPlayer('p1', {team: [species: 'cinccino', ability: 'Cute Charm', moves: ['sleeptalk']]});
const cinccino = battle.p1.active[0];

assert.hasAbility(cinccino, 'Cute Charm', 'Does not have Cute Charm'); // Ouput: True - PASS

```

## assert.holdsItem
Checks to see if a pokemon is holding an item.

## assert.trapped

## assert.cantMove

## assert.cantUndo

## assert.cantTarget

## assert.statStage

## assert.hurts

## assert.hurtsBy

## assert.constant

## assert.sets

## assert.throwsAsync

## assert.doesNotThrowAsync

## assert.strictEqual

## assert.deepStrictEqual

## assert.notStrictEqual

## assert.notDeepStrictEqual

## assert.ok

## assert.false