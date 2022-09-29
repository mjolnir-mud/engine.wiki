## Getting Started

### Golang
Mjolnir is written in Golang, and as such, you will need to have a working Golang environment. If you are new to Golang,
you can find a good introduction [here](https://tour.golang.org/welcome/1).

### Mjolnir Template
The easiest way to get started with Mjolnir is to use the [template](https://github.com/mjolnir-mud/template). The 
template provides a starting point for your game, and includes a number of plugins that you can use to add new features
to your game.

#### Directory Structure

The template is organized into a number of directories:

* `command_sets` - Contains the [command sets]() for your game.
* `commands` - Contains the [commands]() for your game.
* `config` - Contains the configuration files for your game. For more information see the [configuration]() section.
* `controllers` - Contains the [controllers] for your game.
* `data_sources` - Contains the [data sources]() for your game.
* `entities` - Contains the [entities types]() for your game.
* `systems` - Contains the [systems]() for your game.

#### Configuration

The template configuration can be found within the `config` directory. By default Mjolnir uses MongoDB for its
database, and Redis for its in-memory data store, both of which are available in the `docker-compose.yml` file. The
configuration includes sane defaults for both of these services, but you can change them if you wish.

The Mjolnir engine plugins are configured in the `config/plugins.go` file. The template includes the core Mjolnir
engine plugins. Additional plugins can be added by calling the `engine.RegisterPlugin` function within
`ConfigurePlugins` in that file. Keep in mind that plugins are loaded in the order they are registered, so if you
have a plugin that depends on another plugin, you should register the dependency first.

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

## Controllers

Provided by the [controllers plugin](), controllers are responsible for handling interactions from the player. A 
controller implements the [`Controller`]() interface.

Controllers can be used to build any number of different functionalities into a game. For example, one could build
a message board controller, complete with in-game post editor. Another example would be a controller that allows
players to enter an "afk" mode, where they can still receive messages, but their character is otherwise removed from
the game world.

The default [`GameController`]() provided in the template is a simple example of a controller that passes player input
to the command parser. Other more complex controller examples can be found in the [`accounts plugin`]().


## Plugin Development

Plugins are the primary way to extend the functionality of the engine. Plugins are registered with the engine, and
then configured and started. The engine provides a number of plugins that provide basic functionality, such as
[accounts](https://github.com/mjolnir-mud/enigne/plugins/accounts), [templates](https://github.com.mjolnir-mud/engine/plugins/templates),
[data_sources](https://github.com/mjolnir-mud/engine/plugins/data_sources), and others. For a full list of core plugins
view the [plugins directory](https://github.com/mjolnir-mud/engine/tree/master/plugins). For detailed documentation on
each plugin, see the plugin's respective README.


### The Plugin Interface

Plugins have a [simple interface](https://github.com/mjolnir-mud/engine/blob/master/pkg/plugin/plugin.go) that is
required to be implemented. The engine expects to plugins to be registered as an instance of an implementation of that
interface.

### Creating Your First Plugin

To create your first plugin, you will need to create a new Go package. The package name should be the name of your
plugin. For example, if you are creating a plugin called `myplugin`, the package name should be `myplugin`. Here is
an example of a simple plugin:

```go
package myplugin

import (
    "github.com/mjolnir-mud/engine/pkg/plugin"
)

type plugin struct{}

func (p plugin) Name() string {
    return "myplugin"
}

func (p plugin) Registered() {
    // do something when the plugin is registered
}

var Plugin = plugin{}
```

The `Name` function should return the name of the plugin. The `Registered` function is called when the plugin is
registered with the engine. This is a good place to register new commands, callbacks, and other features. You will
notice that the plugin is exported as avariable named `Plugin`. This is the variable that the engine will use to
register the plugin.

### Plugin Dependencies

Sometimes a plugin may depend on another plugin. For example, a plugin that adds a new command may depend on the
`command_parser` plugin. To ensure that the dependencies are available before the plugin is registered, the plugin
should call the `engine.EnsureRegistered` function. This function will check to see if the plugin is available, and if
it is not, it will cause a `panic`. Here is an example of a plugin that depends on the `command_parser` plugin:

```go
package myplugin

import (
	"github.com/mjolnir-mud/engine"
	"github.com/mjolnir-mud/engine/pkg/plugin"
)

type plugin struct{}

func (p plugin) Name() string {
	return "myplugin"
}

func (p plugin) Registered() {
	engine.EnsureRegistered("command_parser")
}

var Plugin = plugin{}
```

### Engine Hooks

As discussed in the [[Developer-Guide]], the engine provides a number of hooks that can be used to add new features. The
`Registered` function is a good place to register new hooks. Here is an example of a plugin that registers a new
`System` with the `ecs` plugin:

```go

package myplugin

import (
    "github.com/mjolnir-mud/engine"
    "github.com/mjolnir-mud/engine/pkg/plugin"
)

type plugin struct{}

func (p plugin) Name() string {
    return "myplugin"
}

func (p plugin) Registered() {
    engine.EnsureRegistered("ecs")

    engine.RegisterAfterServiceStartCallback("world", func() {
		ecs.RegisterSystem(mySystem.System)
    })
}

var Plugin = plugin{}
```

### Registering Your Plugin

If you are using the [template](https://github.com/mjolnir-mud/template) to create your game, you can add your plugin
by updating the `plugins.go` file within the `config` directory. Ensure that your plugin is registered after any of
its dependencies.

## Testing





## Startup Callbacks

The Mjolnir engine provides a mechanism for plugins to register a callback that will be called when the engine has
initialized. There are several callbacks that can be registered, and they are called in the following order:

* **BeforeStart** - Registered by calling the `engine.RegisterBeforeStartCallback` function. This callback is called
  before the engine has started, but after it is initialized. Specifically, before start callbacks are called before the
  `Registered` callback is called for each plugin. If for some reason the engine needs some extra configuration to
  be executed before the plugins are registered, this is the callback to use.


* **BeforeServiceStart** - Registered by calling the `engine.RegisterBeforeServiceStartCallback` function. This
  callback is called after the engine has started, for the specified service.


* **BeforeStartForEnv** - This callback is called before the engine has started, but after it is initialized, and only
  if the engine is running in the specified environment. This callback is registered by calling the
  `engine.RegisterBeforeStartForEnvCallback` function. This callback is useful for plugins that need to perform some
  initialization before the engine starts, but only in certain environments.


* **BeforeServiceStartForEnv** - This callback is called after the engine has started, for the specified service, and
  only if the engine is running in the specified environment. This callback is registered by calling the
  `engine.RegisterBeforeServiceStartForEnvCallback` function. This callback is useful for plugins that need to perform
  some initialization after the engine starts, but only in certain environments.


* **AfterStart** - Registered by calling the `engine.RegisterAfterStartCallback` function. This callback is called
  after the engine has started, and after the `Registered` callback has been called for each plugin. This callback is
  useful for plugins that need to perform some initialization after the engine starts, but before the game world is
  started.


* **AfterServiceStart** - Registered by calling the `engine.RegisterAfterServiceStartCallback` function. This callback
  is called after the engine has started, for the specified service, and after the `Registered` callback has been called
  for each plugin. This callback is useful for plugins that need to perform some initialization after the engine starts,
  but before the game world is started.


* **AfterStartForEnv** - This callback is called after the engine has started, and only if the engine is running in the
  specified environment. This callback is registered by calling the `engine.RegisterAfterStartForEnvCallback` function.
  This callback is useful for plugins that need to perform some initialization after the engine starts, but only in
  certain environments.


* **AfterServiceStartForEnv** - This callback is called after the engine has started, for the specified service, and
  only if the engine is running in the specified environment. This callback is registered by calling the
  `engine.RegisterAfterServiceStartForEnvCallback` function. This callback is useful for plugins that need to perform
  some initialization after the engine starts, but only in certain environments.

## Events

The Mjolnir Engine utilizes an event publishing system using [Redis PubSub](https://redis.io/topics/pubsub) to allow
services to communicate with each other. Keep in mind the event system is not utilized for events that happen within
the game, instead the [ecs plugin](https://github.com/mjolnir-mud/plugins/ecs) provides this functionality. For an in 
depth overview of the event system, see the [[Event System]] page.