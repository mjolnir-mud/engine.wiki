The Mjolnir MUD Engine gets its flexibility and extensibility from its robust plugin support. Even a game instance is 
itself a plugin. The requirements for a plugin are very simple, it needs to implement the 
[plugin interface](https://github.com/mjolnir-mud/engine/blob/master/pkg/plugin/plugin.go), and needs to be registered
before `engine.Start()` is called.

## The Plugin Interface 

Plugins implment only a single `Registered()` callback. This callback is called as soon as the plugin is registered with
the engine. This is the time to perform any initialization that the plugin needs, including registering before and 
after engine start callbacks, setting up connections, or anything else that the plugin needs to do. It is expected that
if any of the startup callbacks fail, the plugin will panic. Failures on the stop callbacks should not be fatal.

Below is a simple plugin implementation.

```go
package plugin

import (
	"fmt"

	"github.com/mjolnir-mud/engine"
)

type plugin struct{}

func (p plugin) Name() string {
	return "simple-plugin"
}

func (p plugin) Registered() error {
	engine.RegisterBeforeStart(func() {
		fmt.Sprintf("before start")
	})

	return nil
}

var Plugin = plugin{}
```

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

