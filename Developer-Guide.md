## Key Concepts

### The Engine

The core engine doesn't provide a lot of functionality on its own. It provides the basic framework for registering,
configuring, and running plugins, a connection to a Redis server, and basic logging and CLI functionality.

### Plugins

Plugins are the primary way to extend the functionality of the engine. Plugins are registered with the engine, and
then configured and started. The engine provides a number of plugins that provide basic functionality, such as
[accounts](https://github.com/mjolnir-mud/enigne/plugins/accounts), [templates](https://github.com.mjolnir-mud/engine/plugins/templates),
[data_sources](https://github.com/mjolnir-mud/engine/plugins/data_sources), and others. For a full list of core plugins
view the [plugins directory](https://github.com/mjolnir-mud/engine/tree/master/plugins). For detailed documentation on
each plugin, see the plugin's respective README.

Custom plugins can be created to provide additional functionality. For more information on creating plugins, see the
[[Plugin Development Guide]].

### Environments

The engine supports multiple environments. The default environment is `dev`, but other environments can be added by
updating the configuration.

### Services

The engine by default has two services that are started: `world` and `telnet_portal`. The `world` service is responsible 
for running the game world, and the `telnet_portal` is responsible for accepting connections from telnet clients and
routing them to the `world` service.

### Startup Callbacks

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

### Events

The Mjolnir Engine utilizes an event publishing system using [Redis PubSub](https://redis.io/topics/pubsub) to allow
services to communicate with each other. Keep in mind the event system is not utilized for events that happen within
the game, instead the [ecs plugin](https://github.com/mjolnir-mud/plugins/ecs) provides this functionality. For an in 
depth overview of the event system, see the [[Event System]] page.

## [[Plugin Development Guide]]
## [[Event System]]
## [[ECS (Entity Component System)]]