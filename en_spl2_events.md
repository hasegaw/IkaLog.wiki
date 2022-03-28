# Event logging for Splatoon 2

## killed

```
        {
            "type": "killed",
            "at": 133.8
        },
```

## dead

```
        {
            "type": "dead",
            "at": 154.0,
        },
        {
            "type": "dead",
            "at": 154.0,
            "cause": "nzap85"
        },
```

## special_activation

format
```
        {
            "type": "special_activation",
            "special": "missile",
            "at": 57.3,
            "me": false
        },
```

* Cramblitz specific

```
        {
            "type": "ranked_battle_event",
            "value": "we_broke",
            "at": 48.0
        },
        {
            "type": "ranked_battle_event",
            "value": "they_broke",
            "at": 48.0
        },
        {
            "type": "ranked_battle_event",
            "value": "we_back",
            "at": 48.0
        },
        {
            "type": "ranked_battle_event",
            "value": "they_back",
            "at": 48.0
        },
```


* Splatzone specific

```
        {
            "type": "ranked_battle_event",
            "value": "we_got",
            "at": 48.0
        },
        {
            "type": "ranked_battle_event",
            "value": "they_got",
            "at": 48.0
        },
        {
            "type": "ranked_battle_event",
            "value": "we_lost",
            "at": 48.0
        },
        {
            "type": "ranked_battle_event",
            "value": "they_lost",
            "at": 48.0
        },
```


* Tower Control & Rainmaker specific

```
        {
            "type": "ranked_battle_event",
            "value": "we_took",
            "at": 48.0
        },
        {
            "type": "ranked_battle_event",
            "value": "they_took",
            "at": 48.0
        },
        {
            "type": "ranked_battle_event",
            "value": "we_lost",
            "at": 48.0
        },
        {
            "type": "ranked_battle_event",
            "value": "they_lost",
            "at": 48.0
        },
```

* Common events for all ranked battles

```
        {
            "type": "ranked_battle_event",
            "value": "we_lead",
            "at": 48.0
        },
        {
            "type": "ranked_battle_event",
            "value": "they_lead",
            "at": 48.0
        },
        {
            "type":"objective",
            "position":"-17",
            "at":62.2
        }
```