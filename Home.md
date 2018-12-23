Welcome to the Beyond wiki!

# Command List
## Console Commands
Commands only accessible to the host through the command prompt that corresponds to the server. These are particularly important for externally performing admin commands, managing accounts, and setting accounts as Admins.
* **npm install**: Installs the required node modules for the server. Typically only necessary upon initial downloading of the host files, and may be completely unnecessary in the future.
* **node index.js [port]**: Starts the server on the designated port. Any of the functions below naturally require the server to be running to be recognized.
* **Remove [name(;name2...)]**: Removes the given usernames from the logins and deletes their settings. As a necessary measure, this also disconnects any of the named users.
* **Ban [name]**: Prevents the given username from logging in, and prevents that IP from logging into the server. Also disconnects the named user.
* **Unban [name]**: Removes a user from the ban list, allowing them to log in again.
* **Mute [name]**: Prevents a user from posting or editing posts.
* **Unmute [name]**: Undoes a previous mute on a user.
* **Boot [name]**: Disconnects the given username if they are connected.
* **Guest/Player/Admin [name]**: Sets the given username to the given permission level.
* **Announce [text]**: Sends a server announcement to all connected clients. Follows the same HTML limitations as client posts.
* **ListPlayers**: Lists the usernames and permission levels of the players that are currently logged in.
* **ListAccounts**: Lists all registered usernames and their permission levels.
* **ListBans**: List all banned IPs and usernames.
* **Shutdown**: Closes the server.

## Admin Commands
Commands accessible to users who have their permission level set to Admin, through the client interface. Many of them are accessed by right-clicking the name of a user that is logged in through the Players Online tab of the interface, while others are directly accessed from the Admin Commands tab.
* **Make Guest/Player/Admin (User)**: Identical to the Guest/Player/Admin [name] console commands above. Available by right-clicking a player's name in the Players Online tab or a player's post as well as commands in the Admin Command list, allowing selection from the full list of accounts.
* **Boot/Ban/Unban/Mute/Unmute/List Bans**: Identical to the console commands of the same names above. **Boot** is only available by right-clicking a player's name in the Players Online tab or a player's post.
* **Edit Rules**: Modifies the written rules of the server that are displayed upon login. Allows basic HTML for text decoration.
* **Edit MOTD**: Modifies the written Message of the Day that is displayed upon login. Allows basic HTML for text decoration.
* **Edit Default Profile**: Modifies the default character profile, displayed when players set the profiles of their characters. This can be used to define required fields specific to the server or alter the basic formatting. Allows any HTML.
* **Edit World Info**: Modifies the page displayed upon the login screen. This can be used to display initial info regarding the setting and nature of the server. Allows any HTML.
* **Edit Title**: Modifies the text of the browser tab. For logs and databases, this server title appears in parentheses. Allows no HTML.
* **Set Public**: Takes a Discord ID and sets the server as public, periodically pinging the Beyond Hub.
* **Set Private**: Sets the server back to the default and stops pinging.
* **Clean Logs**: Removes all log files, in room folders and otherwise, that are below the given number of KB in size. Please note that this is permanent, use it with discretion.
* **Show Admin Logs**: Displays a list of all admin commands used, and who they were used by and on, for accountability.
* **Open Lists**: Opens a Character Database-like list of characters in the tab, allowing modification and deletion of profiles.

## Player Commands
Commands accessible to users who have their permission level set to Player or Admin, through the client interface. Most are accessed through the Player Commands tab of the interface or by right-clicking their characters.
* **[Persistent] Narrate**: Allows the user to send messages to the IC box, typically for the sake of setting a scene or describing a situation. These messages use the text color of the user. Allows basic HTML for text decoration. Can also be accessed by right-clicking the IC box. The Persistent Narrate command creates a box that will not close after one message.
* **Create Dice [Dice]d[Faces]!**: Creates a dice macro with the given number of dice and faces, with exploding (rolling another die when you roll the maximum amount) as an option. For example, Dice can be set to 2 and Faces to 6 to roll two six-sided die.
* **Roll (dice)**: Rolls the given dice macro and outputs the result to the OOC box. Accessed by left-clicking the dice macro in question.
* **Private Roll (dice)**: Rolls the given dice macro and outputs the result only to the user. Accessed by right-clicking the dice macro in question.
* **Delete (dice)**: Deletes a created dice macro. Accessed by right-clicking the dice macro in question.
* **Say (derivative)**: Makes a post in quotation marks to the IC box with the right-clicked character derivative.
* **Action/Unnamed (derivative)**: Makes an action post to the IC box with the right-clicked character derivative. Unnamed will create an action post without the character's name included.
* **Edit (post)**: Allows modification of the text content of an IC post. The original version will be available in the logs regardless, by clicking the edited post. Only works for the user's own posts.
* **Full Edit (character post)**: Allows modification of the text, derivative, and post type of an IC character post. The original version will be available in the logs regardless, by clicking the edited post. Only works for the user's own posts.
* **Delete Post (post)**: Removes an IC post from being displayed. It will still be available in the logs.

## Guest Commands
Commands accessible to any user through the client interface.
* **Enter Checkbox OFF/ON**: Toggles the default setting of the checkbox in posting modals, which determines whether enter sends the post or simply performs a line break. Using shift+enter for line breaks works in either case.
* **Menu Buttons OFF/ON**: Toggles buttons in the command tabs that allow opening the context menu without right-clicking, for mobile and other situations where right-clicking is problematic.
* **Compact Characters OFF/ON**: Toggles the display of derivatives in the Characters tab. When ON, derivatives will appear in compact rows without names (these can be found by mousing over), and dragging will snap horizontally rather than vertically.
* **Listed Icons OFF/ON**: Toggles the display of the first icon in the Characters tab. When ON, the first face icon of a character will appear next to their name when the derivative list is collapsed, similar to a derivative.
* **Input an OOC Message**: While not a command button, typing into the bottom bar and pressing enter allows messages to be sent to the OOC box, prefaced with the user's name. Allows basic HTML for text decoration.
* **Set Text Color**: Allows the user to set the default color used for their OOC messages, dice rolls, and Narrations.
* **Open Logs/Database/Character Database**: Opens the index of the given section of the server, allowing navigation to various log files and character profiles by clicking the links therein.
* **Set Notifications**: Opens a modal to add usernames, character names, or character IDs to be notified for upon posting. This notification temporarily changes the browser tab's icon and name and highlights the post in yellow for a short time.
* **Set Rooms**: Opens a modal to add rooms to listen to from the main 'lobby'. Any posts from these rooms will be tagged with the name of the room they originate from. Also, Active and Action Modals will display a drop-down menu with any rooms that have been set to send posts to that room.
* **Show Rules**: Displays the rules into the OOC box again. Typically useful to look over them again or browse changes to them since login.
* **Show MOTD**: Displays the Message of the Day into the OOC box again. Typically useful to look over it again or browse changes to it since login.
* **Show World Info**: Opens a window with the World Info page that was previously displayed at login. Typically useful to look over it again or browse changes to it since login.
* **Show Default Profile**: Opens a modal with the default profile HTML, allowing it to easily be browsed, previewed, and copied.
* **Show Charlist Stats**: Outputs the number of groups, characters, and derivatives the player has.
* **New Character**: Opens a modal for character creation, accessed by right-clicking in the Characters tab.
* **New Group**: Opens a modal for group creation, accessed by right-clicking in the Characters tab.
* **Modify Derivatives (character)**: Opens a modal for editing the right-clicked character, allowing new derivatives to be added after creation and old ones to be modified or deleted en masse. Select none of the preexisting derivatives to add new ones.
* **Delete Character (character)**: Removes the right-clicked character from the user's character list.
* **Set Profile (character)**: Sets the profile linked to the character's id in the Character Database.
* **Edit Derivative (derivative)**: Opens a modal to modify the right-clicked derivative's display options.
* **Delete Derivative (derivative)**: Removes the right-clicked derivative from the user's character list.
* **Mod from Derivative (derivative)**: As Modify Derivatives, but the defaults for color and text formatting are taken from the given derivative rather than the character's first derivative.
* **Omit Say (derivative)**: Makes a post in quotation marks to the OOC box with the right-clicked character derivative.
* **Omit Action/Unnamed (derivative)**: Makes an action post to the OOC box with the right-clicked character derivative. Unnamed will create an action post that omits the character's name.
* **Test Say (derivative)**: As Omit Say, but only displays for the user.
* **Test Action/Unnamed (derivative)**: As Omit Action/Unnamed, but only displays for the user.
* **Set Active Character (character)**: Creates a persistent box for making posts to either IC or OOC. Select the FI of the derivative you intend to make a post with; IC, Omit, or Test; and Action, Say, or Unnamed, then make your posts as if you had selected the appropriate command with the selected derivative.
* **Whisper (User)**: Sends a message exclusively to the user right-clicked in the Players Online tab.
* **Notify for Character (character post)**: Immediately adds the character ID of a given character to the user's notifications, by right-clicking an IC post. **Stop Notifying (C)** appears instead when the ID is already on the notification list and undoes this.
* **Notify for Player (IC post)**: Immediately adds the username of a given post to the user's notifications, by right-clicking an IC post. **Stop Notifying (P)** appears instead when the username is already on the notification list and undoes this.
* **Clear IC/OOC**: Accessed by right-clicking the box you wish to clear, it empties the box of all posts. This does not affect logs or the interface of other players.

## Database Commands
Commands exclusive to the database section. All of them are performed by right-clicking an Entry or Directory.
* **Add Entry (directory)**: Opens a modal to add an Entry into the right-clicked Directory.
* **Add Directory (directory)**: Opens a modal to add a subdirectory into the right-clicked Directory. Requires Admin permission level.
* **Delete (entry/directory)**: Prompts deletion of the right-clicked Entry or Directory. Requires Admin permission level; entries may also be deleted by their creators.
* **Move To... (entry/directory)**: Opens a modal for moving the right-clicked Entry or Directory (and, in the latter case, all of its children) to another directory. Requires Admin permission level.
* **Edit (entry/directory)**: Opens a modal to modify a preexisting Entry or Directory. Requires Admin permission level or to be the creator of the post.
* **Lock/Unlock (directory)**: Locks or unlocks a directory. When a directory is locked, only Admins can make changes to the directory and its children.
* **Open in New Tab (entry)**: Opens an entry in its own window, instead of displaying it on the given page.
* **Search**: Allows searching the entire database by title or text content. All results are displayed in the opened modal.
* **Toggle Names**: Displays usernames next to posts in the database, or disables this display when active.
* **Login**: Used to Login. Use the same Login as in the main server, to retrieve your permissions. Necessary to make changes to the Database.

# User Interface
## Main Page
TODO: Fill this out

## Character Database
TODO: Fill this out

## Logs
![An example logs page](https://i.imgur.com/uphbrTp.png)

The logs files are organized into sections by the month and year which they occurred on. These sections can be left-clicked to display or hide their contents. Within each section is a list of hyperlinks which lead to the actual logs files when clicked on. At the bottom of the page is a search section, where one can search the logs for any string. The search results will be displayed in a new tab, either as a list of hyperlinks to the logs files containing the specified search string or as the string "No results found!" if the search string is not found at all.

## Database
![An example database](https://i.imgur.com/q0QJEFm.png)

The database is divided into two sections: The navigation pane, and the display pane. The two sections are divided by a bar which can be slid left or right to resize the displays. The navigation pane is laid out like a file system, with what will henceforth be called directories and entries. When created, a directory will contain nothing; this can be changed by right-clicking the directory and pressing "Add Entry" or "Add Directory". Entries are simply HTML pages, and should be written as such. When you left-click the name of an entry in the navigation pane, it will be displayed in the display pane on the right. A directory will start closed (see 2), and can be left-clicked to be opened (see 1) and closed again to display or hide its contents. Every database consists of one top-level directory, called "database", which cannot be deleted or renamed.

In order to modify the database, one must log in using their login information from the main page of the server. If one wishes to see who created an entry, the Toggle Names button will display or hide the names of the creators of all visible entries. The Search button will create a popup box which will allow one to search entries for keywords in the title or body. The results may then be left-clicked as one would in the navigation pane.