The Game object is associated (in this module) with a variety of pre-defined methods.

But before we being with those methods, let's examine the variables that come with the `Game` object.

## Variables inherited from `Game`:

* **players**

  * `players*: seq[Player]`
  * this sequence contains the player objects that are actually playing the game. The default `Player` class
    simply asks the end-user to choose what move to make via the local shell/terminal. But other players can be
    created; such as AI players and framework-specific players.

    This sequence also determines position. So, the player at index 0 is player 1, the player at index 1 is
    player 2, etc.

* **current_player_number**

  * `current_player_number*: int`
  * This is the player currently playing a turn in the game. It defaults to 1 (`players[0]`), but that can be
    overridden with the `setup` method. See `setup` below.

* **winner_player_number**

  * `winner_player_number*: int`
  * This is the player number of the winner of the current game.

    If the value is 0 (const `NO_WINNER_YET`), it means that there is not currently a winner.

    If the value is -1 (const `STALEMATE`), it means that the game reached the point where neither player
    can possibly win. A tie, for example, can create a stalemate condition.

    By default, a value of 0 also means the game is not over yet. But that behavior can be changed by overriding
    the `'is_over` method. See `is_over` below.

## Methods That Must Be Overridden

The following four methods MUST be redefined in your inherited object in order for the game rules engine to work.

### setup

`method setup*(self: Game, players: seq[Player])`

By itself, the `Game` object has no information about the game play itself. For example, if writing a checkers game, it doesn't know about the playing pieces or the 8x8 board. When inheriting from the Game object, you generally add those properties. The setup method is where you "setup" those properties to the conditions expected at the beginning of the game. In the case of checkers, for example, you would establish that the where the individual checker pieces are placed on the board using the `setup` method.

To get the expect default behavior for the inherited properties of `Game`, call the `default_setup` method at the start of your `setup`. For example:

```
method setup*(self: Checkers, players: seq[Player]) =
  self.default_setup(players)
  self.board = [
    [x, R, x, R, x, R, x, R],
    [R, x, R, x, R, x, R, x],
    [x, R, x, R, x, R, x, R],
    [e, x, e, x, e, x, e, x],
    [x, e, x, e, x, e, x, e],
    [B, x, B, x, B, x, B, x],
    [x, B, x, B, x, B, x, B],
    [B, x, B, x, B, x, B, x]
  ]
```

### make_move

`method make_move*(self: Game, move: string): string`

blah blah

### possible_moves[_seq]

`method possible_moves_seq*(self: Game): seq[string]`
_or_
`method possible_moves*(self: Game): OrderedTable[string, string]`

blah blah

### determine_winner

`method determine_winner(self: Game)`

blah blah

## Methods That Are Good to Override

### method status*(self: Game): string

## Other Methods


### method current_player*(self: Game) : Player

### method winning_player*(self: Game) : Player

### method next_player_number*(self: Game): int

### method finish_turn*(self: Game)

### method is_over*(self: Game): bool

### method default_setup*(self: Game, players: seq[Player])

```
  self.players = players
  self.player_count = len(self.players)
  self.current_player_number = 1
  self.winner_player_number = 0
```

### method play*(self: Game) : seq[string]

## Methods Required By AIs

### method scoring*(self: Game): int


