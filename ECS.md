The ECS plugin provides a powerful but curiously simple 
[Entity Component System](https://en.wikipedia.org/wiki/Entity_component_system) 
architecture built on top of [Redis](https://redis.com/). The plugin heavily leverages the 
functionality or Redis as its primary source for game entity memory storage, allowing the game world 
to restart without losing game state.

## Entities

Entities are simply a combination of a unique identifier, a type,  and a set of components. The 
unique identifier can be any string, but is typically a UUID for entities that are created at
runtime. The type is a string that represents the [EntityType]() constructor that was used to create
the entity. The type is strictly enforced, and cannot be changed once the entity is created.
Components are simply key-value pairs that are stored in Redis. See [Components]() for more
information on utilizing components.

### Unique Identifier
The unique identifier is case-insensitive unique to an instance. It may be comprised of
only alphanumeric characters, and hyphens.

### EntityType
An EntityType is a constructor that implements the [EntityType]() interface. It is used as the primary
source about initial state for entities. Entity types are not intended to be used directly, but rather
they are registered with the ECS plugin and the `ecs.CreateEntity()` function is called to create the
entity of the specified type so long as the type is registered. Here is an example of a basic
`EntityType` implementation:

```go
package character 

type characterType struct{}

func (c characterType) Name() string {
	return "character"
}

func (c characterType) Create(id string, components map[string]interface{}) map[string]interface{} {
	components["persist"] = "characters"

	start := viper.GetString("character_starting_location")

	if components["location"] == nil {
		components["location"] = start
	}

	return args
}

var Type = characterType{}
```

As you can see, the `Create` function accepts an id, and a map of components. It then adds a "persist"
component which is used by the `persistence` system to save the entity state to `MongoDB`, It also 
adds a "location" component which is used by the `room` system to place the character in the room.

We can then register this system with the ECS plugin like so:

```go
ecs.RegisterEntityType(character.Type)
```

And then we can create a character entity like so:

```go
ecs.CreateEntity("character", map[string]interface{}{
    "name": "Bacon",
})
```

Some plugins provide default entity types, the developer can override the default entity types by creating
their own with the same name, and registering it. That new entity type will be used instead of the default
when the `ecs.CreateEntity()` function is called. This allows the behavior of the default entity types to
be able to be modified to the developers needs.

## Components

Components represent key-value pairs that are stored in Redis. The key is a string that represents the
name of the component. The value is a string that represents the value of the component. The ECS plugin
supports the following component types:

* string
* int
* int64
* map
* set

Once a component is set, the type is strictly enforced. When a component is added, the type is inferred
from the value using `reflect.TypeOf(value).String()`.

#### Maps and Sets

Once values are set for a map or set component, the value types are enforced. Elements within a set
must have the same type.

## Systems

Systems implement the [System]() interface. Systems are responsible for updating the state of entities
and react to changes in the state of the components they are watching. Systems are registered with the
ECS plugin using the `ecs.RegisterSystem()` function. Much like entities, systems can often be added
by various plugins, but can also be added and overridden by the developer. Here is an example system
that persists the state of entities to MongoDB:

```go
type system struct{}

type entity struct {
	ID         string                 `bson:"_id"`
	Components map[string]interface{} `bson:"components"`
}

func (s system) Name() string {
	return "persistence"
}

func (s system) Component() string {
	return "persist"
}

func (s system) Match(key string, _ interface{}) bool { return true }

func (s system) WorldStarted() {}

func (s system) ComponentAdded(entityId string, _ string, _ interface{}) error {
	Persist(entityId)

	return nil
}

func (s system) ComponentUpdated(entityId string, _ string, _ interface{}, _ interface{}) error {
	Persist(entityId)

	return nil
}

func (s system) ComponentRemoved(entityId string, _ string, _ interface{}) error {
	Persist(entityId)

	return nil
}

func (s system) MatchingComponentAdded(_ string, _ string, _ interface{}) error { return nil }

func (s system) MatchingComponentUpdated(_ string, _ string, _ interface{}, _ interface{}) error {
	return nil
}

func (s system) MatchingComponentRemoved(_ string, _ string, _ interface{}) error { return nil }

func Persist(entityId string) {
	collection, err := entity_registry.GetStringComponent(entityId, "persist")

	if err != nil {
		return
	}

	if collection != "" {
		components := ecs.AllComponents(entityId)

		e := entity{
			ID:         entityId,
			Components: components,
		}

		c := db.Collection(collection)

		opts := &options.UpdateOptions{}
		opts.SetUpsert(true)

		_, err := c.UpdateOne(context.Background(), bson.M{"_id": entityId}, bson.M{"$set": e}, opts)

		if err != nil {
			panic(err)
		}
	}
}

var System = system{}
```

This system will cause the character entity to be persisted to MongoDB whenever a component value for
the entity changes.

### System Events

Components trigger two types of events when they are changed, one is a global event which calls callbacks
such as `ComponentAdded`, `ComponentUpdated`, and `ComponentRemoved` when any component update occurs
for an entity where one of its components matches the system's component. The other event is a local
event which calls callbacks such as `MatchingComponentAdded`, `MatchingComponentUpdated`, and
`MatchingComponentRemoved` *only* when the component update occurs on a component that matches the
system's component.