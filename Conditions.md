## Attribute
```yaml
type: MMOCORE_ATTRIBUTE
attribute: 'strength'
operation: 'AT_LEAST'
value: '1'
```

`attribute` id of attribute is compared(defined in MMOCore/attributes.yml)

`value` value that is compared to attribute vaule , integer between 0 and 2147483647

`operation` performed operation, possible values: EQUALS, DIFFERENT, AT_LEAST, LESS_THAN

## Class
```yaml
type: MMOCORE_CLASS
class: 'warrior'
operation: 'EQUALS'
```
`class` id of class(filename without .yml) that is compared to player class using operation

`operation` performed operation, possible values: EQUALS, DIFFERENT


## Main class level
```yaml
type: MMOCORE_MAIN_LEVEL
operation: 'AT_LEAST'
value: '1'
```

`value` value that is compared to player main class level, integer between 0 and 2147483647

`operation` performed operation, possible values: EQUALS, DIFFERENT, AT_LEAST, LESS_THAN

## Profession level
```yaml
type: MMOCORE_PROFESSION_LEVEL
profession: 'mining'
operation: 'AT_LEAST'
value: '1'
```

`profession` id of profession which level is compared(filename without .yml)

`value` value that is compared to player profession level, integer between 0 and 2147483647

`operation` performed operation, possible values: EQUALS, DIFFERENT, AT_LEAST, LESS_THAN