# etherlab-nodejs Docs

## Methods
- [List of Methods](./Methods)

## Creating slaves.json configuration
- [How to translate ethercat cstruct to slaves.json](./create-slaves-json)

## JSON Structure for Slaves Configuration

**Note:** Some fields can accept integer as number, in decimal form, or as string, in hexadecimal form. As hexadecimal string, the field must be prefixed with **0x**

### Top-level Schemas

*   [SlavesConfiguration](./slave-configuration "All attached slaves must be defined in here") – `https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json`

### Other Schemas

#### Objects

*   [PDOEntry](./slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry) – `https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items`

*   [SDOEntry](./slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos-sdoentry) – `https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items/properties/entries/items`

*   [Slave](./slave-configuration-slave) – `https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items`

*   [SyncManager](./slave-configuration-slave-properties-syncs-syncmanager) – `https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items`

*   [startupParameters](./slave-configuration-slave-properties-parameters-startupparameters) – `https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/parameters/items`

#### Arrays

*   [parameters](./slave-configuration-slave-properties-parameters "List of Startup Parameters to be set before running ethercat instance") – `https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/parameters`

*   [pdos](./slave-configuration-slave-properties-syncs-syncmanager-properties-pdos "PDO entries") – `https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos`

*   [sdos](./slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry-properties-sdos "Map PDO from SDO entries") – `https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos/items/properties/entries`

*   [syncs](./slave-configuration-slave-properties-syncs "SM configurtion") – `https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs`

### Version Note

The schemas linked above follow the JSON Schema Spec version: `http://json-schema.org/draft-07/schema`
