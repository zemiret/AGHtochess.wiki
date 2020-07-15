# Constants 

- Max hp: 100,
- Board size: 6x8

## Game phases

- STORE 
- BATTLE
- BATTLE_RESULT
- GAME_END


# Protokół komunikacji

## Frontend -> Coordinator

GET ws://communicator/ws?nickname=nick

## coordinator -> frontend

### Info 
```json
{
    "messageType": "INFO/ERROR",
    "payload": {
        "message": "Something happened"
    }
}
```

### Game state

```json
{
    "messageType": "STATE_CHANGE",
    "payload": {
        "phase": "STORE/BATTLE/QUESTION",
        "phaseEndsAt": 14241242141, // unix timestamp
        "round": 3,
        "gameResult": "WIN/LOSS",
        "player": {
            "username": "nickname",
            "hp": 100,
            "money": 1000,
        },
        "enemy": {
            "username": "nickname",
            "hp": 100,
            "money": 1000,
        },
        "question": ,
        "store": [
            "unit": {
                "id": "43", // id jednostki, nie typu
                "attack": 1,
                "defense": 10,
                "magicResist": 10,
                "criticalChance": 40,
                "hp": 100,
                "range": 40,
                "attackSpeed": 10,
                "type": "MAGICAL/PHYSICAL",
                "price": 100
            },
            "questions": {
          		"EASY": {
					"id": 1124,
					"text": "Question?",
					"answers": [
						{"id": 1, "text": "answer #1"},
						{"id": 1, "text": "answer #1"},
					]
				},
          		"MEDIUM": {
					"id": 1124,
					"text": "Question?",
					"answers": [
						{"id": 1, "text": "answer #1"},
						{"id": 1, "text": "answer #1"},
					]
				},
          		"HARD": {
					"id": 1124,
					"text": "Question?",
					"answers": [
						{"id": 1, "text": "answer #1"},
						{"id": 1, "text": "answer #1"},
					]
				}
            }
        ],
        "units": [
            {
                "id": "43", // id jednostki, nie typu
                "attack": 1,
                "defense": 10,
                "magicResist": 10,
                "criticalChance": 40,
                "hp": 100,
                "range": 40,
                "attackSpeed": 10,
                "type": "MAGICAL/PHYSICAL",
                "price": 100
            }
        ],
        "unitsPlacement": [
            {"unitId": "434", "x": 34, "y": 44},
            {"unitId": "434", "x": 34, "y": 44},
        ],
        "enemyUnits": [
            {
                "id": "43", // id jednostki, nie typu
                "attack": 1,
                "defense": 10,
                "magicResist": 10,
                "criticalChance": 40,
                "hp": 100,
                "range": 40,
                "attackSpeed": 10,
                "type": "MAGICAL/PHYSICAL"
            }
        ],
        "enemyUnitsPlacement": [
            {"unitId": "434", "x": 34, "y": 44},
            {"unitId": "434", "x": 34, "y": 44},
        ],
        "battleStatistics": {
            "result": "WIN/LOSS",
            "hpChange": -10,
            "log": [],
        },
    }
}
```

### Question result

```json
{
    "messageType": "QUESTION_RESULT",
    "payload": {
        "result": "CORRECT/INCORRECT",
    }
}
```


## Frontend -> coordinator


### Buying units

```json
{
    "messageType": "BUY_UNIT",
    "payload": {
        "id": 1,
		"questionDifficulty": "EASY",	// optional
		"answerId": 12, // optional
    }
}
```

### Adding unit to a gameboard

```json
{
    "messageType": "PLACE_UNIT",
    "payload": {
        "id": "111",
        "x": 10,
        "y": 33,
    }
}
```

### Removing unit from a gameboard

```json
{
    "messageType": "UNPLACE_UNIT",
    "payload": {
        "id": "111"
    }
}
```

## coordinator -> store unit generator

### Generate units

Request:
```
{
    "round": 10,
}
```

Response:
```
{
    "units": [
        {
            "id": "43", // id jednostki, nie typu
            "attack": 1,
            "defense": 10,
            "magicResist": 10,
            "criticalChance": 40,
            "hp": 100,
            "range": 40,
            "attackSpeed": 10,
            "type": "MAGICAL/PHYSICAL",
            "price": 300
        }
    ]
}
```


### Resolve battle

Request
```
{
 "player1": {
        "units": [
            {
                "id": "42",
                "attack": 1,
                "defense": 10,
                "magicResist": 10,
                "criticalChance": 40,
                "hp": 100,
                "range": 40,
                "attackSpeed": 10,
                "type": "MAGICAL/PHYSICAL",
                "price": 100
            }
        ],
        "unitsPlacement": [
            {"unitId": "42", "x": 2, "y": 4}
        ]
    },
    "player2": {
        "units": [
            {
                "id": "43",
                "attack": 1,
                "defense": 10,
                "magicResist": 10,
                "criticalChance": 40,
                "hp": 100,
                "range": 40,
                "attackSpeed": 10,
                "type": "MAGICAL/PHYSICAL",
                "price": 100
            }
        ],
        "unitsPlacement": [
            {"unitId": "43", "x": 2, "y": 1}
        ]
    }
}
```

Response
```
{
    "winner": 1,
    "playerHpChange": -4,
    "log": [
        {
            "action": "kill",
            "who": "12",
            "whom": "34",
        },
    ]
}
```

