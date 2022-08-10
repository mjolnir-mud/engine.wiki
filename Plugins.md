The Mjolnir MUD Engine gets its flexibility and extensibility from its robust plugin support. Even a game instance is 
itself a plugin. The requirements for a plugin are very simple, it needs to implement the 
[plugin interface](https://github.com/mjolnir-mud/engine/blob/master/pkg/plugin/plugin.go), and needs to be registered
before `engine.Start()` is called.

## The Plugin Interface 

Plugins implement three callbacks, `Registred`, `Start`, and `Stop`. The `Registred` callback is called when the plugin 
is called as soon as the plugin is registered with the engine. The `Start` callback is called when the engine starts, 
and the `Stop` callback is called when the engine stops.

```go
package plugin 

type plugin struct {}

func (p plugin) Name() string {
  return "simple-plugin"
}

func (p plugin) Registered() error {
	return nil
}

func (p plugin) Start() error {
	return nil
}

func (p plugin) Stop() error {
    return nil
}

var Plugin = plugin{}
```

Above is a plugin in its most simple form. Each callback is a function that returns an error. If an error is returned
from the `Registered` or `Start` callback, the engine will fail to start and panic.

### Callbacks

#### Registered
The `Registered` callback is called when the plugin is registered with the engine, this is the appropriate place to do
any necessary initialization and configuration the plugin requires to operate correctly.

#### Start
The `Start` callback is called when the engine starts. Most of the plugins loops, connections, and goroutines are 
started in this callback.

#### Stop
The `Stop` callback is called when the engine stops. This is the appropriate place to do any necessary cleanup such as
closing connections or cleaning up resources.



## Registering With the Game

Plugins are registered with the game within the games `main()` function. Plugins are ordered by their registration
and can often be order dependent. It is important to ensure that interdependent plugins are registered in the correct
order.

```go
func main() {
  //...
  engine.RegisterPlugin(simple_plugin.Plugin)

  engine.Start("mygame")
}
```

## A More Complicated Example

To demonstrate the power of Mjolnir's plugin architecture, let's look at a more complicated example. In this case, lets
create a plugin that  adds a CLI command that prints out all of the entity ids that are currently active within the 
world.

### entity_list_plugin.go
```go
package entity_list_plugin

import (
  "github.com/mjolnir-mud/engine"
  "github.com/mjolnir-mud/engine/plugins/world"
)


type plugin struct {}

func Start() {
  engine.AddCommand(&cobra.Command({
    Use: "list-entities",
    Short: "lists all of the active entity ids"
    Long: "lists all of the active entity ids"
    Run: func(c *cobra.Command) {
       ids := world.AllEntities()

       fmt.Printf("All Entites:\n%s\n", strings.Join(ids, "\n"))
    }
  })
}
```

Now when we register this plugin with the game, you could simply call from the terminal `mygame list-entities` which 
then would print out the list.

## Load Order

Plugins can often depend on one another, in the earlier example the `entity_list_plugin` depends on the `world` plugin.
It is important to ensure that plugins are register in order so that dependencies are correctly initialized. 

