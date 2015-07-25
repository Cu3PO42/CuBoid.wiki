Welcome to the CuBoid wiki!

CuBoid is an IRC bot designed for Pokémon related channels. At this point it is mostly a replica of the now dead CDXCIV's data functionality. Documentation for these commands derived from the original documentation, kindly provided by and used with permission from [SnowPhoenix](https://github.com/SnowPhoenix).

# Data Queries

###$ability

* **Usage:** $ability \<ability\>
* **Description:** Displays the description of the given Pokémon ability.

**Example:**

* **Input:** $ability Magician
* **Output:** \<CuBoid\> Magician: This Pokemon steals the held item of a target it hits with a move.

---

###$eggdata

* **Usage:** $eggdata \<pokemon\>
* **Descriptrion:** Provides the gender ratio, approximate number of steps needed to hatch an egg, the egg groups, and the possible abilities of a given Pokémon.

**Example:**

* **Input:** $eggdata Ekans
* **Output:** \<CuBoid\> Ekans: [Gender] 50% M, 50% F | [Hatch Cycles] 5,120 | [Egg Groups] Field / Dragon | [Abilities] Intimidate / Shed Skin DW: Unnerve

---

###$learn
* **Usage:** $learn \<pokemon\> \<move\>
* **Description:** Tells you whether or not the given Pokémon can learn the given move, in addition to giving you the methods by which the Pokémon can learn it if it can. At this point the underlying database does unfortunately not contain info about event only moves and those new to ORAS. False negatives are possible in these cases.

**Example:**

* **Input:** $learn Ekans Haze
* **Output:** \<CuBoid\> Ekans can learn Haze via 6th Gen Level Up at Level 41

---

###$move
* **Usage:** $move \<move\>
* **Description:** Returns information on the given Pokémon move.

**Example:**

* **Input:** $move nature power
* **Output:**  
\<CuBoid\> [Nature Power] Category: Status | Type: Normal | BP: -- | Acc: -- | PP: 20 (32)  
\<CuBoid\> Attack depends on terrain (default Tri Attack).

---

###$stats
* **Usage:** $stats \<pokemon\> [specific parameters] - If specific parameters aren't given, shows basic info on a Pokemon: its type, base stats, abilities, and base stat total. If specific parameters such as a level (in the form 'lvl 100'), nature, EVs (in the form '100 (hp|atk|def|spatk|spdef|spd)'), and so forth are given, it calculates the stats the Pokémon will have.

**Example with no parameters:**

* **Input:** $stats Lugia
* **Output:** \<CuBoid\> Lugia: (Psychic/Flying) 106/90/130/90/154/110 [0] Pressure [HA] Multiscale | BST: 680

**Example with parameters:**

* **Input:** $stats Lugia lvl 70 calm 252 spdef
* **Output:** \<CuBoid\> Lugia: (Psychic/Flying) 250/136/208/152/314/180

---

###$type
* **Usage:** $type \<primary\> [secondary]
* **Description:** Displays the weaknesses and resistances of a Pokémon with the given typing.

**Example:**

* **Input** $type Bug Fire
* **Output** 4x weak to: Rock; 2x weak to: Water, Flying; 4x resistant to: Grass; 2x resistant to::Ice, Fighting, Bug, Steel, Fairy

---

###$types
* **Usage:** $types \<attacking type\> \<defending type\>
* **Description:** Tells you whether an attacking type attack will deal super effective, neutral, ineffective, or no damage against the defending type specified.

**Example:**

* **Input:** $types Water Rock
* **Output:** \<CuBoid\> Water deals super effective damage against Rock.


# Random bits

###$tell
* **Usage:** $tell \<user\> \<message\>
* **Description:** CuBoid will deliver the specified message to the specified user the next time it sees that user speaking in a channel.
* **Note:** In order to use this command, your nick must be registered with NickServ.  To register your nickname with NickServ, type `/msg nickserv register <password> <email>`. When your nick is registered, use `/msg nickserv identify <password>` to authenticate.

**Example:**

* **Input:** $tell SnowPhoenix <3
* **Output (sender's end):** \<CuBoid\> I'll pass that on.
* **Output (recipient's end, as /query):**  
\<CuBoid\>        Cu3PO42 said a few seconds ago to tell you: <3

---

###$calc
* **Usage:** $calc \<math\>
* **Description:** Calculates the value of the given numerical expression, taking the proper order of operations into account. Go [here](http://mathjs.org/docs/expressions/syntax.html) to find out exactly what yo9u can and can't do.

**Example:**

* **Input:** $calc 2 + 2 ^ 2 * 3
* **Output:** \<CuBoid\> 14

---

###$ping
* **Usage:** $ping
* **Description:** CuBoid will reply with "PONG". You will want to use this to check if the bot is experiencing any problems.

---

###$docs
* **Usage:** $docs
* **Description:** Link to this page.

---

###s('3')/ and \\('3')z
* **Usage:** s('3')/ **OR** \\('3')z
* **Description:** These commands can be used to fabulously high-five another user who does the opposite command.


**Example:**

* **Input:**  
<Raia> s('3')/  
<Lenian> \\('3')z  
* **Output:**  
\<CuBoid\> Raia s('3')/\\('3')z Lenian  
\<CuBoid\> ~FABULOUS~

# Typegame

This bot also implements Dkbot's typegame. By default it is only active in #TypeGame. If you are a channel operator and would like to have it enabled in your own channel, please contact Cu3PO42 about it.

###$typegame
* **Usage:** $typegame
* **Description:** This will start a new round of typegame. To guess just type your guess in the channel, or use '$guess \<guess\>'. If a round is already running, you will be reminded of that.

**Example:**

* **Input:** $typegame
* **Output:** \<CuBoid\> Name 2 Pokémon with the type Poison/Ground!

---

###$scramble

* **Usage:** $scramble
* **Description:** This will start a new round of the scramble game. To guess just type your guess in the channel, or use '$unscramble \<guess\>'. If a round is already running, you will be reminded of that.

**Example:**

* **Input:** $scramble
* **Output:** \<CuBoid\> Unscramble this name: O N G Z N O R B

---

Please do note that both can be running at the same time, however guesses that are not prefixed with the appropriate command will be attributed to the most recently invoked one.