## COMPONENTS

**Type**: \[[[ObjectList|Object-Property-Type]]]

* TYPE: \[[[Enum|Enum-and-EnumValue-Property-Values]]] defines what type of components that is
    * BOARD: \[[[EnumValue|Enum-and-EnumValue-Property-Values]]] a board where PIECES can be placed and moved
        * FORMAT: \[[[Enum|Enum-and-EnumValue-Property-Values]]] defines the shape of the tiles in the board
            * SQUARE: \[[[EnumValue|Enum-and-EnumValue-Property-Values]]] traditional square format with 4 sides (perspectives)
                * SIZE_X: [Integer(N)]
                * SIZE_Y: [Integer(N)]
            * HEX: hexagonal board, for now this boards don't have a specific size and they grow on demand
    * PIECE: a component that goes on BOARDS
        * PLAYER_OWNED: [Bool] if true, the player that have it and the piece receives an attribute called 'Color' that will always match. This pieces need to be part of the players STARTING_SET or else cannot be created.
        * MOVEMENTS: [ObjectList]
            * WHERE: [ObjectRef] in what BOARD the PIECE can use this movement
            * PERSPECTIVE: [Bool] define if the movement is based on the players perspective, by default it isn't
            * TYPE: [Enum]
                * SQUARE:
                    * MOVE_X: [Integer(N)]
                    * MOVE_Y: [Integer(N)]
    * PIECES_SET: a place where you can gather pieces outside of the board for all sort of purposes, all players have a PIECE_SET by default that can be referenced as 'Hand'