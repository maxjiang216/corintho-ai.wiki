The move class is a lightweight class representing moves in Corintho. There are 96 total possible moves in Corintho so they are easy to enumerate. Integer enumeration is useful as move legality is represented by a boolean array in the Monte Carlo search tree. Memory usage is also minimized this way. During usage, the integer is converted to a move object, which encodes the properties of the move so that the board transformation can be applied.

This class does not need to interface with Python code.

Attributes
* `mtype`: boolean. `true` for place moves and `false` for move moves.
* `ptype`: integer. The piece of a place move. `0` for bases, `1` for columns, and `2` for capitals.
* `row1`: integer. Row of placement in place moves and row of the starting space in move moves.
* `col1`: integer. Column of placement in place moves and column the starting space in move moves.
* `row2`: integer. Row of the destination space in move moves.
* `col2`: integer. Column of the destination space in move moves.

Methods:
* Ternary constructor. Called by `get_move_from_id` to construct place moves.
* Quaternary constructor. Called by `get_move_from_id` to construct move moves.

Functions:
* `get_move_from_id`. Converts integer to move object. Used to apply moves to a game.
* `encode_place`. Returns integer representing place move. Used when enumerating legal moves.
* `encode_move`. Returns integer representing move move. Used when enumerating legal moves.