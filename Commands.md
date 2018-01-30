AnotherTwitchChatBot comes preloaded with several commands out of the box, but as of version 0.1.0 there is no included documentation on them, so this will serve as that for now.

***

# Playlist Commands
## !playlist [load/shuffle/togglereq/import]
### !playlist load [path to directory]
Sets the current playlist contents to the music files located in the required path.
### !playlist shuffle
Shuffles the playlist.
### !playlist togglereq
Toggles on/off accepting new song requests.
### !playlist import [YouTube playlist URL]
Downloads the given YouTube playlist into the "playlists" folder and switches to that once the download has completed.
## !play
Plays the playlist.
## !pause
Pauses the playlist.
## !skip
Skips to the next track.
## !volume [0-100]
Sets the playlist volume to the given number.
## !currentsong / !song
Returns the song currently playing.
## !songrequest / !songreq / !sr [YouTube URL / Search Query]
Adds a song to the request queue, if enabled.
# Twitch Commands
## !game
Returns the current game.
# Miscellaneous Commands
## !8ball
Shakes a magic 8-ball and returns the result.
## !giveaway [start/end]
### !giveaway
Joins the current giveaway, if applicable.
### !giveaway start
Starts a new giveaway.
### !giveaway end
Ends the running giveaway.