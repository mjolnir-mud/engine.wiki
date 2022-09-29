## Golang
Mjolnir is written in Golang, and as such, you will need to have a working Golang environment. If you are new to Golang,
you can find a good introduction [here](https://tour.golang.org/welcome/1).

## Mjolnir Template
The easiest way to get started with Mjolnir is to use the [template](https://github.com/mjolnir-mud/template). The 
template provides a starting point for your game, and includes a number of plugins that you can use to add new features
to your game.

### Directory Structure

The template is organized into a number of directories:

* `command_sets` - Contains the [command sets]() for your game.
* `commands` - Contains the [commands]() for your game.
* `config` - Contains the configuration files for your game. For more information see the [configuration]() section.
* `controllers` - Contains the [controllers] for your game.
* `data_sources` - Contains the [data sources]() for your game.
* `entities` - Contains the [entities types]() for your game.
* `systems` - Contains the [systems]() for your game.

### Configuration

The template configuration can be found within the `config` directory. By default Mjolnir uses MongoDB for its
database, and Redis for its in-memory data store, both of which are available in the `docker-compose.yml` file. The
configuration includes sane defaults for both of these services, but you can change them if you wish.

The Mjolnir engine plugins are configured in the `config/plugins.go` file. The template includes the core Mjolnir
engine plugins. Additional plugins can be added by calling the `engine.RegisterPlugin` function within
`ConfigurePlugins` in that file. Keep in mind that plugins are loaded in the order they are registered, so if you
have a plugin that depends on another plugin, you should register the dependency first.