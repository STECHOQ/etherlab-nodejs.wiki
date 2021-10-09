# Untitled undefined type in SlavesConfiguration Schema

```txt
https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/product_code
```

Slave's product code (in integer or hexadecimal string).

| Abstract            | Extensible | Status         | Identifiable            | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                                          |
| :------------------ | :--------- | :------------- | :---------------------- | :---------------- | :-------------------- | :------------------ | :------------------------------------------------------------------------------------------------------------------ |
| Can be instantiated | No         | Unknown status | Unknown identifiability | Forbidden         | Allowed               | none                | [slave-configuration.schema.json*](../../../etherlab-nodejs/slave-configuration.schema.json "open original schema") |

## product_code Type

any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-product_code.md))

## product_code Constraints

**pattern**: the string must match the following regular expression: 

```regexp
^0x[0-9a-fA-F]+
```

[try pattern](https://regexr.com/?expression=%5E0x%5B0-9a-fA-F%5D%2B "try regular expression with regexr.com")

## product_code Examples

```json
"0x0fa43052"
```

```json
262418514
```
