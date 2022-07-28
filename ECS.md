The ECS plugin provides a powerful but curiously simple [Entity Component System](https://en.wikipedia.org/wiki/Entity_component_system) architecture built on top of [Redis](https://redis.com/). The plugin heavily leverages the functionality or Redis as its primary source for game entity memory storage, allowing the game world to restart without losing game state.

## Entities

Entities are simply unique ids. These ids can be simple strings, or uuids that join various components together. Entities are created by passing in an implementor of the [`EntityType`]() interface to the `ecs.AddEntity()` function.