## Overview

The [ecs plugin](https://github.com/mjolnir-mud/plugins/ecs) provides a powerful and flexible entity component system 
for the Mjolnir engine. The ecs plugin is a plugin that is loaded by the engine, and provides the following features:

* [Redis](https://redis.io/) based persistence for entities and components.
* A simple API for creating and querying entities, components, and systems.
* A powerful event based method for managing systems.
* Strongly typed components.

## Entities
Entities are simply a unique identifier that can be used to group components together. Entities can be independently
created and added to the entity registry, allowing a developer to create an entity without specifically adding it to
the game world. Entities can also be created and added to the game world in a single step.

### Entity IDs
Entity IDs are simply a unique identifier that is used to group components together. Entity can be any alphanumeric
string, and an option is provided to generate a random entity ID (using a UUID). Entity IDs are not case sensitive and
are globally unique. If a developer attempts to create an entity with an ID that already exists, an error will be
returned.

### EntityTypes
An `EntityType` is a specialized constructor the implements the [`EntityType interface`](github.com/mjolnir-mud/plugins/ecs/blob/master/entity.go#L12),
and must be registered with the plugin before it can be used. Here is an example of a simple `EntityType`:

```go
package my_entity_type

type MyEntityType struct {
    // ...
}

func (e MyEntityType) Name() string {
    return "my_entity_type"
}

func (e MyEntityType) Create(args map[string]interface{}) map[string]interface{} {
	args["my_entity_name"] = "my_entity_value"
	
	return args
}
```

The `Name` function returns the name of the entity type, and the `Create` function is called when the entity is created.
It takes a map of arguments, and returns a map of arguments. The arguments are passed to the `Create` function from the
`ecs.CreateEntity` function, and can be used to set the initial values of the entity. The `Create` function must return
a map of arguments that represents the components to be added to the entity.

In the above example when an `MyEntityType` entity is created, it will have a component named `my_entity_name` with a
value of `my_entity_value`. Care should be taken when deciding on the component data types, as they will be persisted
and strictly enforced.

#### Registering an EntityType

To register an `EntityType` with the plugin, simply call the `RegisterEntityType` function:

```go
package main

import (
    "github.com/mjolnir-mud/plugins/ecs"
)

func main() {
    ecs.RegisterEntityType(MyEntityType{})
}
```

### Creating an Entity

To create an entity, simply call the `CreateEntity` function passing the name of the entity type and a map of arguments:

```go
package main

import (
    "github.com/mjolnir-mud/plugins/ecs"
)

func main() {
    entity, err := ecs.CreateEntity("my_entity_type", map[string]interface{}{
        "my_entity_name": "my_entity_value",
    })
}
```

If the entity type is not registered, an error will be returned. It is important to note that the `CreateEntity`
function does not actually add an entity to the game world. It simply creates an entity and returns it. To add an
one would call the `AddEntity` or the `AddEntityWithID` function.

For a good example on how to use the `CreateEntity` function, take a look at how the [sessions plugin](https://github.com/mjolnir-mud/plugins/sessions/blob/master/sessions.go#L32)
creates a new session.

### Adding an Entity

To add an entity to the game world, simply call the `AddEntity` function:

```go
package main

import (
    "github.com/mjolnir-mud/plugins/ecs"
)

func main() {
    id, err = ecs.AddEntity("my_entity_type", map[string]interface{}{
        "my_entity_name": "my_entity_value",
    })
    
    if err != nil {
        // handle error
    }
}
```

The `AddEntity` function will create an entity and add it to the game world. It will return the entity ID of the newly
created entity. If the entity type is not registered, an error will be returned.

You may also add an entity with a specific ID by calling the `AddEntityWithID` function:

```go
package main

import (
    "github.com/mjolnir-mud/plugins/ecs"
)

func main() {
    id, err = ecs.AddEntityWithID("my_entity_type", "my_entity_id", map[string]interface{}{
        "my_entity_name": "my_entity_value",
    })
    
    if err != nil {
        // handle error
    }
}
```

If the entity ID is already in use, an error will be returned.

### Removing an Entity

To remove an entity from the game world, simply call the `RemoveEntity` function:

```go
package main

import (
    "github.com/mjolnir-mud/plugins/ecs"
)

func main() {
    err = ecs.RemoveEntity("my_entity_id")
    
    if err != nil {
        // handle error
    }
}
```

If the entity ID is not in use, an error will be returned.