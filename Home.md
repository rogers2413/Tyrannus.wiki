# TYRANNUS
## Introduction

**Tyrannus** is a simple role-playing action game where the player fights several monsters in their path to defeat the evil ruler Tyrannus. In each fight within the game, the player trades blows with the enemy monster, choosing either a physical, spirit, or trick attack. While the enemy has a set amount of damage they always attack with, the player can get bonuses or deductions to their inflicting damage based on both the type of attack they performed and the resistances or weaknesses of the enemy creature. After each fight, the player will gain a bonus to their maximum health and base attack damage followed by becoming fully healed. Should the player die at any point of the game, they will reach a game over screen and will have to restart their quest. However, if the player manages to slay Tyrannus, they will win the game, which is no easy feat.

## Design
**Tyranus** takes in 4 inputs and outputs to 33 different outputs. These inputs include a separate input for each type of attack and another for the internal clock of the FPGA board while the outputs include 28 outputs to 4 separate LED hex-grids alongside 5 outputs for writing to the small LCD display located near the middle of the FPGA board. Then within the program, 5 processes control at what point in the game the player is at, and what both their and their enemy's health is.
The program keeps track of whatever point the player is currently at in the game by running a finite state machine using the states: WIN, LOSS, START, TRANSITION, GOBLIN, OGRE, BEAST, GUARD, SORC, JESTER, and TYRANT. Alongside this, global variables storing the player's base health, current health, base damage, and enemy's health and damage are present for use in calculations later in the program.

### main game
As the name describes, _main game_ is where most of the math and work of the actual gameplay takes place. At each state, the process responds whenever the internal clock ticks or the player pushes one of the 3 keys mapped to the various attack types they are able to perform. Whenever the program is in the START state, any of these keys, when pressed, will start the game and proceed the FSM into the first fight, GOBLIN. For each of the 7 fight states, whenever the player presses a key, depending on what attack the player uses and what the enemy's strengths and weaknesses are, the program will calculate the amount of damage the player does to the monster by multiplying their base damage by a factor of 2, 1, or 0.5 and then subtracting this value from the enemy's health value. At that point the program checks the enemy's health value. If the program sees that this integer value is less than 1, then it will send the program into the TRANSITION state and set a separate state variable _prev state_ to whatever state the FSM is currently leaving. This is true for every fight outside of the Tyrant fight, whereas special conditions are in place. Meanwhile, if the enemy's health value is still 1 or greater after the player's main attack, the enemy's damage value is deducted from the player's current health. With both health values now updated, the program checks to see if the player's current health value is less than 1. If it is, then the FSM is moved into the LOSS state and the game is over, otherwise, the program takes the updated health values and waits for another attack button press to continue the fight.

Inside the TRANSITION state, another, smaller FSM is taking place. Based on the _prev state_ variable initialized inside the main FSM, this state waits for the player to press one of the 3 keys before continuing past the transition state into the next fight. When one of the attack keys is pressed, the process sets the next state to be loaded as whatever the next fight inside the hierarchy (GOBLIN > OGRE > BEAST > GUARD > SORC > JESTER > TYRANT) would be, such that if the previous state was the GOBLIN state then the next state to be loaded is the OGRE state. Alongside this, the program then increments the player's base damage by 2 and their base health value by 5, resets their current health to the new base health value, then moves onto the next state.

The two final states to be discussed are the TYRANT and the WIN states. The WIN state, like the LOSS state, is a game ending point for the player where if they send input through one of the 3 attack keys the game restarts at the START state. In the TYRANT state, the basic program functions that govern every other fight are the same outside of 2 key differences. The first is a simple rotation algorithm in which the Tyrant is always weak to one attack and strong against another. So for example, the Tyrant might be weak to physical attacks and strong against spirit attacks. This weakness-strength combination is set to change at every tick of the internal clock or at the hit of a key. The determined values are set by 6 separate signals, a set of 3 signals to determine whether the Tyrant is strong against a certain type of attack and another set of 3 to determine whether the Tyrant is weak to a certain type of attack. The other key difference in this fight is that when the Tyrant's health value drops down past 1, the FSM moves into the WIN state rather than the TRANSITION state.

### screen load text
This process's main goal is to map everything needed for the LCD display. Writing to 5 outputs in our entity, this process incrementally reads a single 8-bit value from the string provided by _screen set text_ until it reaches the end of the string, then sending that set of values into the LCD display where they are displayed in format.

### enemy health to text
This process performs a constant evaluation of the enemy's health value for use in the _screen set text_ process. Storing the digits of the enemy's health value in three different integers, each found by using combinations of division and modulus such as enemyHP / 100 (hundreds-value), (enemyHP / 10)mod10 (tens-value), and enemyHP mod 10 (ones-value). It then places each of these digits inside a case statement and writes them in hexadecimal format to an 8-bit signal used later in the _screen set text_ process based on which value they are.

### screen set text
_Screen set text_ is a simple process in which depending on the current state of the main state machine, the process writes an array of 8-bit signals (referred to as string) to a global value within the program for use in _screen load text_. Each string is comprised of 32 8-bit values as the LCD display is a 2x16 grid of possible characters for display. Each string starts off with the enemy name, followed by the top half of the enemy sprite, the enemy's health value (as determined by _enemy health to text_), then ending with the bottom half of the enemy sprite, all with spaces between them.

### health to text
This process functions similar to the _enemy health to text_ function in that it performs a constant evaluation of the player's current health value for the use of player feedback. However, unlike _enemy health to text_, this process actively uses the health digits gained to set values to 8 different 1-bit signals that are mapped to the LED hex-grids just below the screen. In addition to mapping the signals so the LED grids display "hPXX" where XX is however much health the player currently has, the process also has the functionality of sending high signals to each of the grids whenever the player is in the WIN, LOSS, TRANSITION, or START states, as this will turn off the LEDs since the player has no use of watching their health outside of battle.

## Known Issues

### Issues
* One key issue during the course of this project was my lack of understanding on how to code for the LCD display. Despite looking desperately for information on the circuit piece, I could find very little that covered as to how to generally program to it.
* The hex-grids wouldn't display correctly.
* At times the button keys wouldn't respond to input.

### Possible Solutions
* If I had started earlier and been more involved and focused on specifically finding a generic LCD display coding example, the LCD display could've been working near the end.
* A solution would be to streamline and optimize _health to text_. It would make pursing the lines easier for debugging alongside putting less pressure on the FPGA board for calculating those hex-grid values.
* Starting the debugging process from the get-go, as I was coding the project, so as to have found that the keys weren't responding earlier and being able to assess what the underlying problem that was causing it was.

## Intellectual Property

### IP
All code outside from the screen_load_text process and screen_set_text is original code to the program.

### Merits
Most code pertaining to LCD display screen (namely the screen_load_text and screen_set_text processes) are based off code from Gerry O'Brien at digital-circuitry.com.

## Conclusion
Though plagued with communication, syncing and debugging issues on the board, Tyrannus functions just as an old turn-based action-role-playing game did back several years ago. The player still runs through the dungeon, fighting monster after monster on a quest to defeat the overarching tyrant to become the hero at the end of the day. This project took place over the course of about 26 hours involving coding, paperwork, algorithm evaluation, and debugging. Roughly 850 lines of code were used in VHDL for this project and about 3% of the logical functionalities of the board were used.

## References
O'Brien, Gerry [digital-circuitry.com](http://www.digital-circuitry.com/Projects_LCD_DISPLAYS.htm)