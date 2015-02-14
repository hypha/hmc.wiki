# Features
1. Richer console functionality
    1. Proper parser
    1. Rich syntax
    1. Richer display
        1. Display title, year, episode info, duration, rating etc. in listing (make configurable) INSTEAD of filename
        1. Order by name, year, duration, ratings, ...
        1. When a directory only includes one media file (or one media file and a sample) and no other directories, list (and operate on) the media instead of the directory
    1. Implement help system
1. Recognize media files
    1. Create a database / cache of media
        1. Retain information from web and the time of retrieval
        1. Retain media information (duration, size, codec, audio tracks, subtitles etc.)
        1. Retain information on usage:
        1. When it was added to database
        1. Last update time
        1. Last playback request time
        1. Last playback position
        1. Database entry creation time
        1. Last trailer request time and its URL
        1. Last info request time
        1. Subtitles and time obtained or found
        1. Obtain information and subtitles for listed files from network in the background as soon as they are listed
1. New or improved functionality
    1. Play whole directory (e.g. play 5 - plays the directory withour having to enter the directory)
    1. Recursive playback (e.g. play -r)
    1. When operating (e.g. info, trailer, play) on a directory, 
    1. Remember last playback position when user has stopped mid-way
    1. Automatically obtain subtitles and retain them in a separate location (e.g. /home/username/.hmc/subtitles/vault/Movies/Rocky.Horror.Picture.Show/Sweet.Transvestite.en.srt - and make this OS-agnostic)
1. Implement (REST?) API
    1. Separate out the console client
    1. Implement android client
    1. Implement web client
1. Implement settings system
    1. Display format
    1. Default sort order
    1. Network proxy
    1. Preferred language
    1. Subtitle settings
        1. Default on/off
        1. Size
        1. Default language
        1. Default location for retrieved subtitles (file location / separate location)
    1. Playback settings
1. Abstract away the player specifics
    1. Implement libmpv
    1. Implement mplayer2
    1. Implement vlc
1. Implement multi-user functionality
    1. Implement credential store and authentication
    1. Implement privilege system
1. Implement synchronised playback to sync the media transport of multiple hmc's (or other players)

# Issues
1. Rotten tomato now doesn't always match the right film. 
