# startupParameters Schema

```txt
https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/parameters/items
```



| Abstract            | Extensible | Status         | Identifiable | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                                          |
| :------------------ | :--------- | :------------- | :----------- | :---------------- | :-------------------- | :------------------ | :------------------------------------------------------------------------------------------------------------------ |
| Can be instantiated | No         | Unknown status | No           | Forbidden         | Allowed               | none                | [slave-configuration.schema.json*](../../../etherlab-nodejs/slave-configuration.schema.json "open original schema") |

## items Type

`object` ([startupParameters](slave-configuration-slave-properties-parameters-startupparameters.md))

## items Examples

```json
{
  "index": "0x8000",
  "subindex": "0x04",
  "size": 32,
  "value": "0x55"
}
```

# items Properties

| Property              | Type     | Required | Nullable       | Defined by                                                                                                                                                                                                                                                                     |
| :-------------------- | :------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [index](#index)       | Multiple | Required | cannot be null | [SlavesConfiguration](slave-configuration-slave-properties-parameters-startupparameters-properties-index.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/parameters/items/properties/index")       |
| [subindex](#subindex) | Multiple | Required | cannot be null | [SlavesConfiguration](slave-configuration-slave-properties-parameters-startupparameters-properties-subindex.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/parameters/items/properties/subindex") |
| [size](#size)         | Multiple | Required | cannot be null | [SlavesConfiguration](slave-configuration-slave-properties-parameters-startupparameters-properties-size.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/parameters/items/properties/size")         |
| [value](#value)       | Multiple | Required | cannot be null | [SlavesConfiguration](slave-configuration-slave-properties-parameters-startupparameters-properties-value.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/parameters/items/properties/value")       |

## index

Startup Parameter's CoE index (in integer or hexadecimal string).

`index`

*   is required

*   Type: any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-parameters-startupparameters-properties-index.md))

*   cannot be null

*   defined in: [SlavesConfiguration](slave-configuration-slave-properties-parameters-startupparameters-properties-index.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/parameters/items/properties/index")

### index Type

any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-parameters-startupparameters-properties-index.md))

### index Constraints

**pattern**: the string must match the following regular expression: 

```regexp
^0x[0-9a-fA-F]+
```

[try pattern](https://regexr.com/?expression=%5E0x%5B0-9a-fA-F%5D%2B "try regular expression with regexr.com")

## subindex

Startup Parameter's CoE subindex (in integer or hexadecimal string).

`subindex`

*   is required

*   Type: any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-parameters-startupparameters-properties-subindex.md))

*   cannot be null

*   defined in: [SlavesConfiguration](slave-configuration-slave-properties-parameters-startupparameters-properties-subindex.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/parameters/items/properties/subindex")

### subindex Type

any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-parameters-startupparameters-properties-subindex.md))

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

*   Type: any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-parameters-startupparameters-properties-size.md))

*   cannot be null

*   defined in: [SlavesConfiguration](slave-configuration-slave-properties-parameters-startupparameters-properties-size.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/parameters/items/properties/size")

### size Type

any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-parameters-startupparameters-properties-size.md))

### size Constraints

**pattern**: the string must match the following regular expression: 

```regexp
^0x[0-9a-fA-F]+
```

[try pattern](https://regexr.com/?expression=%5E0x%5B0-9a-fA-F%5D%2B "try regular expression with regexr.com")

## value

Startup Parameter's value to be set (in integer or hexadecimal string).

`value`

*   is required

*   Type: any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-parameters-startupparameters-properties-value.md))

*   cannot be null

*   defined in: [SlavesConfiguration](slave-configuration-slave-properties-parameters-startupparameters-properties-value.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/parameters/items/properties/value")

### value Type

any of the folllowing: `integer` or `string` ([Details](slave-configuration-slave-properties-parameters-startupparameters-properties-value.md))

### value Constraints

**pattern**: the string must match the following regular expression: 

```regexp
^0x[0-9a-fA-F]+
```

[try pattern](https://regexr.com/?expression=%5E0x%5B0-9a-fA-F%5D%2B "try regular expression with regexr.com")
