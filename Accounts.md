The Accounts plugin is designed to handle player accounts. It should be noted that accounts are different than player
characters, as an account may be associated with multiple characters.

## Configuration

### AfterLogin Callback

This is a function that is executed after a player successfully logs in. It is passed the session id as an argument. The
callback can be set by calling the `RegisterAfterLoginCallbakc` function before you initialize the game engine, i.e.

```go 
func main() {
   accounts.RegisterAfterLoginCallback(func(sid int) {
      // Do something here
   })
}
```

### AfterSignup Callback

This is a function that is executed after a player successfully signs up. It is passed the session id as an argument.
The callback can be set by calling the `RegisterAfterSignupCallback` function before you initialize the game engine,
i.e.

```go 
func main() {
   accounts.RegisterAfterSignupCallback(func(sid int) {
      // Do something here
   })
}
```

### AfterLogin Callback

This is a function that is executed after a player successfully logs in. It is passed the session id as an argument. The
callback can be set by calling the `RegisterAfterLoginCallbakc` function before you initialize the game engine, i.e.

```go
func main() {
   accounts.RegisterAfterLoginCallback(func(sid int) {
      // Do something here
   })
}
```

### UsernameValidator

This is a function that is used to validate usernames. It is passed the username as an argument and should return an
error whose message is the reason why the username is invalid. The callback can be set by calling the
`RegisterUsernameValidator` function before you initialize the game engine, i.e.

```go
func main() {
   accounts.RegisterUsernameValidator(func(username string) error {
      // Do something here
   })
}
```

The default validator requires usernames to be at least `4` characters long and to contain only alphanumeric characters
as well as underscores and dashes. It also limits the length of the username to `10` characters.

### PasswordValidator

This is a function that is used to validate passwords. It is passed the password as an argument and should return an
error whose message is the reason why the password is invalid. The callback can be set by calling the
`RegisterPasswordValidator` function before you initialize the game engine, i.e.

```go
func main() {
   accounts.RegisterPasswordValidator(func(password string) error {
      // Do something here
   })
}
```

The default validator utilizes a password entropy check to ensure the password is complex enough.

## Accounts EntityType

The default account [`EntityType`]() registered under `accounts` expects to have an `email`, `username`, and 
`hashedPassword` field. Additional fields are permitted, though the entity type does not attempt to enforce any 
restrictions.

## Accounts DataSource
The default `DataSource` registered under `accounts` and utilizes the [MongoDataSource plugin]() to store accounts in a
MongoDB database collection.

## Controllers

The Accounts plugin registers two controllers, a `Login` controller and a `NewAccount` controller.

### Login Controller

The Login controller is registered under the name of `login`. The `create` command can be passed to the controller by
the player to create an account rather than logging in.

## New Account Controller

The NewAccount controller is registered under the name of `new_account`. It will prompt for a `username`, `email`,
`password` and a `passwordConfirmation` and then create an account for the player if the information validates. The `id`
of the account will be the downcased username of the player, enforcing username uniqueness. Passwords are encrypted using bcrypt before being saved.

## Templates

The plugin registers several templates. See the [templates directory]() for a full ist of templates available to the
plugin.