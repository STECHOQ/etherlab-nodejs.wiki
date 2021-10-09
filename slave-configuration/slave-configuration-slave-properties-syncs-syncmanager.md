# SyncManager Schema

```txt
https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items
```



| Abstract            | Extensible | Status         | Identifiable | Custom Properties | Additional Properties | Access Restrictions | Defined In                                                                                                          |
| :------------------ | :--------- | :------------- | :----------- | :---------------- | :-------------------- | :------------------ | :------------------------------------------------------------------------------------------------------------------ |
| Can be instantiated | No         | Unknown status | No           | Forbidden         | Allowed               | none                | [slave-configuration.schema.json*](../../../etherlab-nodejs/slave-configuration.schema.json "open original schema") |

## items Type

`object` ([SyncManager](slave-configuration-slave-properties-syncs-syncmanager.md))

## items Examples

```json
{
  "index": 2,
  "watchdog_enabled": false,
  "pdos": [
    {
      "index": "0x1600"
    },
    {
      "index": "0x1601"
    },
    {
      "index": "0x1602"
    },
    {
      "index": "0x1603"
    }
  ]
}
```

# items Properties

| Property                              | Type      | Required | Nullable       | Defined by                                                                                                                                                                                                                                                                     |
| :------------------------------------ | :-------- | :------- | :------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [index](#index)                       | `integer` | Required | cannot be null | [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-index.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/index")                       |
| [watchdog_enabled](#watchdog_enabled) | `boolean` | Optional | cannot be null | [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-watchdog_enabled.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/watchdog_enabled") |
| [pdos](#pdos)                         | `array`   | Required | cannot be null | [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos")                         |

## index

Sync Manager index

`index`

*   is required

*   Type: `integer`

*   cannot be null

*   defined in: [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-index.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/index")

### index Type

`integer`

## watchdog_enabled

Watchdog status. If omitted, then it would be treated as false.

`watchdog_enabled`

*   is optional

*   Type: `boolean`

*   cannot be null

*   defined in: [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-watchdog_enabled.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/watchdog_enabled")

### watchdog_enabled Type

`boolean`

## pdos

PDO entries.

`pdos`

*   is required

*   Type: `object[]` ([PDOEntry](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry.md))

*   cannot be null

*   defined in: [SlavesConfiguration](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos.md "https://raw.githubusercontent.com/wiki/STECHOQ/etherlab-nodejs/schema/slave-configuration.schema.json#/items/properties/syncs/items/properties/pdos")

### pdos Type

`object[]` ([PDOEntry](slave-configuration-slave-properties-syncs-syncmanager-properties-pdos-pdoentry.md))
