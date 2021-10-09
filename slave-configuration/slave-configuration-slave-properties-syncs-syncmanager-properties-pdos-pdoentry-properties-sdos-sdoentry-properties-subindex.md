# Untitled undefined type in SlavesConfiguration Schema

```txt
https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items/properties/entries/items/properties/subindex
```

SDO CoE subindex to be mapped to PDO (in integer or hexadecimal string).

| Abstract            | Extensible | Status         | Identifiable            | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                                          |
| :------------------ | :--------- | :------------- | :---------------------- | :---------------- | :-------------------- | :------------------ | :------------------------------------------------------------------------------------------------------------------ |
| Can be instantiated | No         | Unknown status | Unknown identifiability | Forbidden         | Allowed               | none                | [slave-configuration.schema.json*](../../../etherlab-nodejs/slave-configuration.schema.json "open original schema") |

## subindex Type

any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry-properties-subindex.md))

## subindex Constraints

**pattern**: the string must match the following regular expression: 

```regexp
^0x[0-9a-fA-F]+
```

[try pattern](https://regexr.com/?expression=%5E0x%5B0-9a-fA-F%5D%2B "try regular expression with regexr.com")
