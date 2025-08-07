# Game Ideas

## Contents

- [Potential Games](#potential-games)

## Potential Games

Must be a 'turn-based' 'board' game.

- Uno
- Chinese Checkers
- Shut the box

## Shut the box

![shut the box](assets/images/shutthebox_869x.jpg)

Roll two dice, returns two values e.g: [2, 5] you can put down tiles 2 and 5, or only tile 7.

If there are no remaining tiles to put down then you lose

If all tiles are down thhen you win.

Is this game too simple. (Yes)

## Uno

![uno](assets/images/uno.jpg)

### Basics

Start with 7 cards, each card has two variables: Color, and number.
If the current card on the board has a color or a number equal to the card you are placing then allow the card to be placed. If not (and you dont have a card) then draw another card.

### Requirements

- Store each card's color and number variables.
- Checks that a card can be played.
- Make a system which randomly draws cards.

### Requirments for an ai opposition

A heirachy of cards, to know which one should be played when.

### Simple Code

Create 5 buttons, each with different color and number variables, randomly show a 'card' with a color and number variable. Only be able to click any which match, if they dont match draw a new card.
