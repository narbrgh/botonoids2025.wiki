Welcome to the botonoids2025 wiki!

ToDo:

1. Make it so observers cannot move their botonoid or send messages; and make it so observers don't have a displayed botonoid
2. Add client-side code to respond to the server message "role not available"
3. Add messages from client -> server to tell everyone lobby status (current players, color availability)


Maybe to do:
1. Add options to the lobby (tileset to use, music)
2. Add a "delay" to the lobby so when everyone clicks ready, there is a 10 second countdown before the starts. (maybe 7 seconds from the lobby -> countdown, then 3 seconds from countdown).


Done
1. implement botonoid update func to check for end of cooldown
2. Implement checking for combos
3. Fixed the "flicker" by implementing lobby
4. Added lobby UI
5. Add code to the lobby -> game transition to actually use the selected skin. Currently it just applies skin based on playerID % 2. Note: I'm anticipating 4 colors and 3 robot models