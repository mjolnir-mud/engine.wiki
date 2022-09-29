## Understanding the Mjolnir API

Mjolnir is broken down into two main components, the `engine` and the `plugins`. The `engine` is responsible for
loading and managing the plugins, and providing the API that the plugins use to interact with the game. The `plugins`
are responsible for implementing the game logic, and providing the game features.

### Engine

The `engine` ties the game together. There are a few important concepts to understand when working with the `engine`:

#### Events
The engine uses Redis [Pub/Sub](https://redis.io/topics/pubsub) to communicate between the various components of the
game. As such it provides an api for working with events. Events themselves are  structs that implement the [`Event`]()
interface. This interface defines the topic that the event is published on and the data that is published.

An easy example is the [`PlayerConnectedEvent`]() found within the `sessions` plugin. It expects an `Id` and the `Topic`
function defines a topic specific to a player.

##### Subscribing to Events
Subscribing to an is done by calling the `engine.Subscribe` function which returns a `Subscription` struct. The
struct defines a `Stop` function which can be used to close the subscription.

Mjolnir handles most events internally. There is typically no real reason to have to subscribe to events manually,
however the engine provides an API to do so if you need to. An example of this usage can be found within the [`ecs]()
plugin.

##### Publishing Events
Publishing events is done by calling the `engine.Publish` function. This function takes an `Event` as its only
parameter. The `engine` will then publish the event to the topic defined by the `Event`'s `Topic` function.

#### Environments
The engine supports multiple environments. The default environment is `dev`, but other environments can be added by
updating the configuration.

#### Services

The engine by default has two services that can be started: `world` and `telnet_portal`. The `world` service is responsible
for running the game world, and the `telnet_portal` is responsible for accepting connections from telnet clients and
routing them to the `world` service.

### Core Plugins

* `accounts` - Provides the ability to create and authenticate accounts.
* `command_parser` - Provides the ability to parse [commands]() and manage [command_sets]().
* `controllers` - Provides the ability to create [controllers]() which handles interactions from the player.
* `data_sources` - Provides the ability to create [data sources]() which provide access to the game data.
* `ecs` - is the [Entity Component System](https://en.wikipedia.org/wiki/Entity_component_system) that Mjolnir uses to
  manage the game entities.
* `mongo_data_source` - Provides a [data source]() that uses MongoDB as the data store.
* `sessions` - Provides the ability to create and manage [sessions]() which represent a connection to the game.
* `telnet_portal` - Provides the ability to create a [portal]() that listens for connections over Telnet.
* `templates` - Provides the games template engine.
