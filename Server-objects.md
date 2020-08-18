## Main class experience
```yaml
type: SERVER_MMOCORE_GIVE_MAIN_XP
value: '1'
```

`value` amount of experience given to main class, integer between 0 and 2147483647

## Profession experience
```yaml
type: SERVER_MMOCORE_GIVE_PROFESSION_XP
profession: 'mining'
value: '1'
```

`profession` id of profession(filename without .yml)

`value` amount of experience given to profession, integer between 0 and 2147483647

## Change Player Class
```yaml
type: SERVER_MMOCORE_CHANGE_CLASS
class: 'warrior'
```

`class` id of class(filename without .yml) that player will be changed to(uses saved class data if it exists for a player)
