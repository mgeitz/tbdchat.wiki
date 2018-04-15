# TBDChat

![TBDChat][TBDChat1]
![TBDChat][TBDChat2]

[TBDChat1]: http://i.imgur.com/lGuTIT2.jpg
[TBDChat2]: http://i.imgur.com/2QfQJIA.jpg

#### Client Features

- Supports orderless interaction
- Configuration file
- auto-reconnect
- Pretty awesome curses interface


### Server Features

#### Register
 * Allows a single registration for any given unique username
 * Stores a SHA256 hashed password associated with each username
 * Saves username/realname/passhash to a file so registration persists after server is shutdown

#### Reacts accordingly to all client commands dependent on client state

#### Chat with n clients at a time

#### Rooms containing unique chat sessions simultaneously
 * Create or join rooms
 * Invite others to join your room
 * Each room supports n clients

#### Sanitizes input fields which require so accordingly

#### SHA256 hashing for password storage

