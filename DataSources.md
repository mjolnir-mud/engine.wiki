The DataSources plugin defines an interface by which data can be loaded, searched and saved from a 
resource. It maintains a registry where individual data sources can be registered for use by the game. 
Data sources must implement the [DataSource]() interface, and be registered.

## Loading 
When an entity is loaded from a data source, it is passed to the `ecs.CreateEntity()` function whose result is the
return value of the `Load()` function. Loading an entity from a data source will never automatically add that entity to
the `ecs` system. It is up to the caller to do this if necessary.

## Searching 
Data sources provide a way to search the source for entities that match a given query. The query a `map[string]interface{}`
which is then used by the data source to search for entities. Each data source may use a different query syntax, but the
following is a common query syntax:

```go
map[string]interface{} {
	"testComponent": "test",
}
```

The above query may search for entities that have a `testComponent` with the value `test`.

## Saving
Data sources provide a way to save entities to a data source. When the `Save()` function is called, the data source
will save the entity with the provided id to the data source in the manner specified by the data source.

## The Data

A data source is expected to operate on `map[string]interface{}` maps, where the keys are strings and the values
represent the components of the entity. The map is also expected to contain a `__metadata` key which is a map
of metadata about the entity. For example, if a JSON data source is used, a single entity would likely be represented
as follows:

```json
{
  "entity_1": {
    "__metadata": {
      "entityType": "player"
    },
    "name": "John Doe",
    "age": "42"
  }
}
```

The `entityType` metadata key is required, and used to determine which entity type within the `ecs` entity registry to 
call `CreateEntity()` with. An error will be returned if the type is not found.

### Data Types
Data sources make no assumptions about data type. The type will be be set by the `ecs` to whatever type it was stored
as in the data source. This can be overridden however, by setting the `type` metadata for that specific component. This
must be done in a very specific way:

```json
{
  "entity_1": {
    "__metadata": {
      "entityType": "player",
      "type:age": "int"
    },
    "name": "John Doe",
    "age": "42"
  }
}
```

Because of the way the `ecs` works, the `type` metadata must be set for each component individually if it is to be used.
The format of the `type` metadata is `type:<entityID>:<componentName>`.

## Existing Plugins

### Mongo Data Source
The Mongo data source is a plugin that allows you to store entities in a MongoDB database. The Mongo record ids will be
the entity ids.

When an entity is loaded from the Mongo data source a `collection` metadata key is set on the entity. This is the name 
of the collection in the Mongo database. When an entity is saved to the Mongo data source, the `collection` metadata key
is used to determine which collection to save the entity to.

### Yaml Data Source
The Yaml data source is a plugin that allows you to store entities in a directory of YAML files. The plugin loads all
files in the directory and merges them into a single set of entities. Entities are defined within YAML files by their
entity id:

```yaml
entity_1:
  __metadata:
    entityType: player
  name: John Doe
  age: 42
```

When loaded the YAML data source will add a `file` metadata key to the entity with the value of the file name from which
the entity was loaded. When that entity is saved, the data source will save the entity to the file with the same name.
