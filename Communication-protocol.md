# Constants 

- Max hp: 100,
- Board size: 6x8

## Game phases

- STORE 
- BATTLE
- QUESTION
- GAME_END


# Protokół komunikacji

## Frontend -> Coordinator

GET ws://coordinator/websocket?nickname=nick

## coordinator -> frontend

### Info 
```json
{
    "message_type": "INFO",
    "payload": {
        "message": "Something happened"
    }
}
```

### Game state

```json
{
    "message_type": "STATE_CHANGE",
    "payload": {
        "phase": "STORE/BATTLE/QUESTION",
        "phase_ends_at": 14241242141, // unix timestamp
        "round": 3,
        "game_result": "WIN/LOSS",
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
        "question": {
            "id": 1124,
            "text": "Question?",
            "answers": [
                {"id": 1, "text": "answer #1"},
                {"id": 1, "text": "answer #1"},
            ]
        },
        "store": [
            {
                "id": 43, // id jednostki, nie typu
                "attack": 1,
                "defense": 10,
                "magic_resist": 10,
                "critical_chance": 40,
                "hp": 100,
                "range": 40,
                "attack_speed": 10,
                "type": "MAGICAL/PHYSICAL",
                "price": 100
            }
        ],
        "units": [
            {
                "id": 43, // id jednostki, nie typu
                "attack": 1,
                "defense": 10,
                "magic_resist": 10,
                "critical_chance": 40,
                "hp": 100,
                "range": 40,
                "attack_speed": 10,
                "type": "MAGICAL/PHYSICAL",
                "price": 100
            }
        ],
        "units_placement": [
            {"unit_id": 434, "x": 34, "y": 44},
            {"unit_id": 434, "x": 34, "y": 44},
        ],
        "enemy_units": [
            {
                "id": 43, // id jednostki, nie typu
                "attack": 1,
                "defense": 10,
                "magic_resist": 10,
                "critical_chance": 40,
                "hp": 100,
                "range": 40,
                "attack_speed": 10,
                "type": "MAGICAL/PHYSICAL"
            }
        ],
        "enemy_units_placement": [
            {"unit_id": 434, "x": 34, "y": 44},
            {"unit_id": 434, "x": 34, "y": 44},
        ],
        "battle_statistics": {
            "result": "WIN/LOSS",
            "hp_change": -10,
            "log": [],
        },
    }
}
```

## Frontend -> coordinator


### Buying units

```json
{
    "message_type": "BUY_UNIT",
    "payload": {
        "id": 1 
    }
}
```

### Answer question

```json
{
    "message_type": "ANSWER_QUESTION",
    "payload": {
        "question_id": 10,
        "answer_id": 321
    }
}
```

### Unit setup

```json
{
    "message_type": "PLACE_UNIT",
    "payload": {
        "id": 111,
        "x": 10,
        "y": 33,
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
            "id": 43, // id jednostki, nie typu
            "attack": 1,
            "defense": 10,
            "magic_resist": 10,
            "critical_chance": 40,
            "hp": 100,
            "range": 40,
            "attack_speed": 10,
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
    "player_1": {
        "units": [
            {
                "id": 43, // id jednostki, nie typu
                "attack": 1,
                "defense": 10,
                "magic_resist": 10,
                "critical_chance": 40,
                "hp": 100,
                "range": 40,
                "attack_speed": 10,
                "type": "MAGICAL/PHYSICAL",
                "price": 100
            }
        ],
        "units_placement": [
            {"unit_id": 434, "x": 34, "y": 44},
            {"unit_id": 434, "x": 34, "y": 44},
        ],
    },
    "player_2": {
        "units": [
            {
                "id": 43, // id jednostki, nie typu
                "attack": 1,
                "defense": 10,
                "magic_resist": 10,
                "critical_chance": 40,
                "hp": 100,
                "range": 40,
                "attack_speed": 10,
                "type": "MAGICAL/PHYSICAL",
                "price": 100
            }
        ],
        "units_placement": [
            {"unit_id": 434, "x": 34, "y": 44},
            {"unit_id": 434, "x": 34, "y": 44},
        ],
    }
}
```

Response
```
{
    "winner": 1,
    "player_hp_change": -4,
    "log": [
        {
            "action": "kill",
            "who": 12,
            "whom": 34,
        },
    ]
}
```