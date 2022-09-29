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
