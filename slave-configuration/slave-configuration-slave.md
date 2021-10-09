# Slave Schema

```txt
https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items
```



| Abstract            | Extensible | Status         | Identifiable | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                                          |
| :------------------ | :--------- | :------------- | :----------- | :---------------- | :-------------------- | :------------------ | :------------------------------------------------------------------------------------------------------------------ |
| Can be instantiated | No         | Unknown status | No           | Forbidden         | Forbidden             | none                | [slave-configuration.schema.json*](../../../etherlab-nodejs/slave-configuration.schema.json "open original schema") |

## items Type

`object` ([Slave](slave-configuration-slave.md))

## items Examples

```json
{
  "alias": 0,
  "position": 0,
  "vendor_id": "0x00000002",
  "product_code": "0x044c2c52"
}
```

```json
{
  "alias": 0,
  "position": 1,
  "vendor_id": "0x00000002",
  "product_code": "0x18503052",
  "syncs": [
    {
      "index": 3,
      "watchdog_enabled": false,
      "pdos": [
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
      ]
    }
  ],
  "parameters": [
    {
      "index": "0x8000",
      "subindex": "0x04",
      "size": 32,
      "value": "0x55"
    }
  ]
}
```

# items Properties

| Property                      | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                         |
| :---------------------------- | :------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [alias](#alias)               | Multiple | Required | cannot be null | [SlavesConfiguration](slave-configuration-slave-properties-alias.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/alias")               |
| [position](#position)         | Multiple | Required | cannot be null | [SlavesConfiguration](slave-configuration-slave-properties-position.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/position")         |
| [vendor_id](#vendor_id)       | Multiple | Required | cannot be null | [SlavesConfiguration](slave-configuration-slave-properties-vendor_id.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/vendor_id")       |
| [product_code](#product_code) | Multiple | Required | cannot be null | [SlavesConfiguration](slave-configuration-slave-properties-product_code.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/product_code") |
| [syncs](#syncs)               | `array`  | Optional | cannot be null | [SlavesConfiguration](slave-configuration-slave-properties-syncs.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs")               |
| [parameters](#parameters)     | `array`  | Optional | cannot be null | [SlavesConfiguration](slave-configuration-slave-properties-parameters.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/parameters")     |

## alias

Slave's alias number (in integer or hexadecimal string).

`alias`

*   is required

*   Type: any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-alias.md))

*   cannot be null

*   defined in: [SlavesConfiguration](slave-configuration-slave-properties-alias.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/alias")

### alias Type

any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-alias.md))

### alias Constraints

**pattern**: the string must match the following regular expression: 

```regexp
^0x[0-9a-fA-F]+
```

[try pattern](https://regexr.com/?expression=%5E0x%5B0-9a-fA-F%5D%2B "try regular expression with regexr.com")

### alias Examples

```json
0
```

## position

Slave's position relative to master (in integer or hexadecimal string).

`position`

*   is required

*   Type: any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-position.md))

*   cannot be null

*   defined in: [SlavesConfiguration](slave-configuration-slave-properties-position.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/position")

### position Type

any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-position.md))

### position Constraints

**pattern**: the string must match the following regular expression: 

```regexp
^0x[0-9a-fA-F]+
```

[try pattern](https://regexr.com/?expression=%5E0x%5B0-9a-fA-F%5D%2B "try regular expression with regexr.com")

### position Examples

```json
0
```

```json
1
```

## vendor_id

Slave's vendor id (in integer or hexadecimal string).

`vendor_id`

*   is required

*   Type: any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-vendor_id.md))

*   cannot be null

*   defined in: [SlavesConfiguration](slave-configuration-slave-properties-vendor_id.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/vendor_id")

### vendor_id Type

any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-vendor_id.md))

### vendor_id Constraints

**pattern**: the string must match the following regular expression: 

```regexp
^0x[0-9a-fA-F]+
```

[try pattern](https://regexr.com/?expression=%5E0x%5B0-9a-fA-F%5D%2B "try regular expression with regexr.com")

### vendor_id Examples

```json
"0x00000002"
```

```json
2
```

## product_code

Slave's product code (in integer or hexadecimal string).

`product_code`

*   is required

*   Type: any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-product_code.md))

*   cannot be null

*   defined in: [SlavesConfiguration](slave-configuration-slave-properties-product_code.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/product_code")

### product_code Type

any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-product_code.md))

### product_code Constraints

**pattern**: the string must match the following regular expression: 

```regexp
^0x[0-9a-fA-F]+
```

[try pattern](https://regexr.com/?expression=%5E0x%5B0-9a-fA-F%5D%2B "try regular expression with regexr.com")

### product_code Examples

```json
"0x0fa43052"
```

```json
262418514
```

## syncs

SM configurtion. Omit this field if the slave is a bus coupler, such as EK1100

`syncs`

*   is optional

*   Type: `object[]` ([SyncManager](slave-configuration-slave-properties-syncs-syncmanager.md))

*   cannot be null

*   defined in: [SlavesConfiguration](slave-configuration-slave-properties-syncs.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs")

### syncs Type

`object[]` ([SyncManager](slave-configuration-slave-properties-syncs-syncmanager.md))

## parameters

List of Startup Parameters to be set before running ethercat instance.

`parameters`

*   is optional

*   Type: `object[]` ([startupParameters](slave-configuration-slave-properties-parameters-startupparameters.md))

*   cannot be null

*   defined in: [SlavesConfiguration](slave-configuration-slave-properties-parameters.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/parameters")

### parameters Type

`object[]` ([startupParameters](slave-configuration-slave-properties-parameters-startupparameters.md))
