# SDOEntry Schema

```txt
https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items/properties/entries/items
```



| Abstract            | Extensible | Status         | Identifiable | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                                          |
| :------------------ | :--------- | :------------- | :----------- | :---------------- | :-------------------- | :------------------ | :------------------------------------------------------------------------------------------------------------------ |
| Can be instantiated | No         | Unknown status | No           | Forbidden         | Allowed               | none                | [slave-configuration.schema.json*](../../../etherlab-nodejs/slave-configuration.schema.json "open original schema") |

## items Type

`object` ([SDOEntry](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry.md))

## items Examples

```json
{
  "index": "0x6000",
  "subindex": "0x01",
  "size": 16,
  "add_to_domain": true,
  "swap_endian": true,
  "signed": false
}
```

# items Properties

| Property                        | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                                                                                                                                                                                |
| :------------------------------ | :-------- | :------- | :------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [index](#index)                 | Multiple  | Required | cannot be null | [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry-properties-index.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items/properties/entries/items/properties/index")                 |
| [subindex](#subindex)           | Multiple  | Required | cannot be null | [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry-properties-subindex.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items/properties/entries/items/properties/subindex")           |
| [size](#size)                   | Multiple  | Required | cannot be null | [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry-properties-size.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items/properties/entries/items/properties/size")                   |
| [add_to_domain](#add_to_domain) | `boolean` | Optional | cannot be null | [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry-properties-add_to_domain.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items/properties/entries/items/properties/add_to_domain") |
| [swap_endian](#swap_endian)     | `boolean` | Optional | cannot be null | [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry-properties-swap_endian.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items/properties/entries/items/properties/swap_endian")     |
| [signed](#signed)               | `boolean` | Optional | cannot be null | [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry-properties-signed.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items/properties/entries/items/properties/signed")               |

## index

SDO CoE index to be mapped to PDO (in integer or hexadecimal string).

`index`

*   is required

*   Type: any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry-properties-index.md))

*   cannot be null

*   defined in: [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry-properties-index.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items/properties/entries/items/properties/index")

### index Type

any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry-properties-index.md))

### index Constraints

**pattern**: the string must match the following regular expression: 

```regexp
^0x[0-9a-fA-F]+
```

[try pattern](https://regexr.com/?expression=%5E0x%5B0-9a-fA-F%5D%2B "try regular expression with regexr.com")

## subindex

SDO CoE subindex to be mapped to PDO (in integer or hexadecimal string).

`subindex`

*   is required

*   Type: any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry-properties-subindex.md))

*   cannot be null

*   defined in: [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry-properties-subindex.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items/properties/entries/items/properties/subindex")

### subindex Type

any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry-properties-subindex.md))

### subindex Constraints

**pattern**: the string must match the following regular expression: 

```regexp
^0x[0-9a-fA-F]+
```

[try pattern](https://regexr.com/?expression=%5E0x%5B0-9a-fA-F%5D%2B "try regular expression with regexr.com")

## size

Size in bit (in integer or hexadecimal string).

`size`

*   is required

*   Type: any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry-properties-size.md))

*   cannot be null

*   defined in: [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry-properties-size.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items/properties/entries/items/properties/size")

### size Type

any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry-properties-size.md))

### size Constraints

**pattern**: the string must match the following regular expression: 

```regexp
^0x[0-9a-fA-F]+
```

[try pattern](https://regexr.com/?expression=%5E0x%5B0-9a-fA-F%5D%2B "try regular expression with regexr.com")

## add_to_domain

Add to Domain or not.

`add_to_domain`

*   is optional

*   Type: `boolean`

*   cannot be null

*   defined in: [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry-properties-add_to_domain.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items/properties/entries/items/properties/add_to_domain")

### add_to_domain Type

`boolean`

## swap_endian

Swap Endianness of this index.

`swap_endian`

*   is optional

*   Type: `boolean`

*   cannot be null

*   defined in: [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry-properties-swap_endian.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items/properties/entries/items/properties/swap_endian")

### swap_endian Type

`boolean`

## signed

This index is signed or unsigned integer.

`signed`

*   is optional

*   Type: `boolean`

*   cannot be null

*   defined in: [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry-properties-signed.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items/properties/entries/items/properties/signed")

### signed Type

`boolean`
