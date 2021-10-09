# PDOEntry Schema

```txt
https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items
```



| Abstract            | Extensible | Status         | Identifiable | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                                          |
| :------------------ | :--------- | :------------- | :----------- | :---------------- | :-------------------- | :------------------ | :------------------------------------------------------------------------------------------------------------------ |
| Can be instantiated | No         | Unknown status | No           | Forbidden         | Allowed               | none                | [slave-configuration.schema.json*](../../../etherlab-nodejs/slave-configuration.schema.json "open original schema") |

## items Type

`object` ([PDOEntry](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry.md))

## items Examples

```json
{
  "index": "0x1600"
}
```

```json
{
  "index": "0x1a00",
  "entries": [
    {
      "index": "0x6000",
      "subindex": "0x01",
      "size": 16,
      "add_to_domain": true,
      "swap_endian": true,
      "signed": false
    }
  ]
}
```

# items Properties

| Property            | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                                                                                                               |
| :------------------ | :------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [index](#index)     | Multiple | Required | cannot be null | [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-index.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items/properties/index")  |
| [entries](#entries) | `array`  | Optional | cannot be null | [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items/properties/entries") |

## index

PDO CoE index (in integer or hexadecimal string).

`index`

*   is required

*   Type: any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-index.md))

*   cannot be null

*   defined in: [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-index.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items/properties/index")

### index Type

any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-index.md))

### index Constraints

**pattern**: the string must match the following regular expression: 

```regexp
^0x[0-9a-fA-F]+
```

[try pattern](https://regexr.com/?expression=%5E0x%5B0-9a-fA-F%5D%2B "try regular expression with regexr.com")

## entries

Map PDO from SDO entries.

`entries`

*   is optional

*   Type: `object[]` ([SDOEntry](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry.md))

*   cannot be null

*   defined in: [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items/properties/entries")

### entries Type

`object[]` ([SDOEntry](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry.md))
