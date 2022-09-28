The DataSources plugin defines an interface by which data can be loaded, searched and saved from a 
resource. It maintains a registry where individual data sources can be registered for use by the game. 
Data sources must implement the [DataSource]() interface, and be registered. The DataSources plugin itself
does not provide any data.

## Creating a DataSource