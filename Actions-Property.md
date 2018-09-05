## ACTIONS

List of actions that can be performed by a player each turn

**Type**: [ObjectList]

* TYPE: [Enum]
    * MULTI_ACTION: [EnumValue] List of actions that can be chosen to be done;
        * ACTIONS
    * MOVE: [EnumValue]
        * TARGET: [ObjectRef] Target BOARD where the player can move pieces;
        * PIECE_SELECTION_RESTRICTIONS: [UndefObjectList]
            * TYPE: [Enum]
                * OWNED: [EnumValue] Only owned pieces in the TARGET board can be moved;
                * KEEP_COHESION: [EnumValue] Defines that the player cannot select pieces that would break the cohesion of a group of pieces;
                * TOP_OF_STACK: [EnumValue] When there is a piece stack only the top most piece can be selected;
            * REVERSE: [Bool] The resetriction is the reverse of its original intention;
    * PLACE_PIECE: [EnumValue]
        * PIECE_SET: [ObjectRef] The BOARD|PIECE_SET where the PIECE will be choose and used to be placed on the board;
        * TARGET: [ObjectRef] The BOARD|PIECE_SET where the selected PIECE will be palced;
        * PLACEMENT_RESTRICTIONS: [UndefObjectList]
            * TYPE: [Enum]
                * NEED_TO_TOUCH: [EnumValue] When placing a piece on the board, it needs to touch a previously placed piecel;
                    * OWNED: The pieces to be tested need to be owned;
                    * ADVERSARY: The touching pieces need to be from the adversary(ies);
            * REVERSE: [Bool] The resetriction is the reverse of its original intention;