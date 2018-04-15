## Client Commands
#### /help
 * Description: Display a list of all available commands.
 * Usage: `/help`
 * Description: Display usage and description for a command.
 * Usage: `/help [command]`
 * Description: Display usage and descriptions for all commands.
 * Usage: `/help all`

#### /exit
 * Description: Safely disconnect from the server and end.
 * Usage: `/exit`

#### /quit
 * Description: Safely disconnect from the server and end.
 * Usage: `/quit`

#### /register
 * Description: Register as a new user.
 * Usage: `/register [username] [password] [password]`

#### /login
 * Description: Login as a previously registered user.
 * Usage: `/login [username] [password]`

#### /who
 * Description: Print a list the list of users in the same room as you.
 * Usage: `/who`
 * Description: Print a list the list of all connected.
 * Usage: `/who all`
 * Description: Print a users real name.
 * Usage: `/who [username]`

#### /invite
 * Description: Invite a user to your current room.
 * Usage: `/invite [username]`

#### /join
 * Description: Requests to join the room of the name given, if it exists join it, otherwise create it and join it.
 * Usage: `/join [roomname]`

#### /setpass
 * Description: Change your current users password.
 * Usage: `/setpass [current_password] [new_password] [new_password]`

#### /setname
 * Description: Change your displayed name.
 * Usage: `/setname [newusername]`

#### /connect
 * Description: Connects the client to a chat server.
 * Usage: `/connect [address] [port]`

#### /debug
 * Description: Toggle debug mode [print out structured content of each packet received].
 * Usage: `/debug`

#### /autoconnect
 * Description: Toggle auto-reconnect on startup.
 * Usage: `/autoconnect`

#### /leave
 * Description: Leave the room you are current chatting in and return to the lobby.
 * Usage: `/leave`

#### /motd
 * Description: Print out the servers message of the day.
 * Usage: `/motd`

#### /list
 * Description: Print out a list of public rooms with active users in them.
 * Usage: `/list`

#### /clear
 * Description: clear contents of chat window.
 * Usage: `/clear`