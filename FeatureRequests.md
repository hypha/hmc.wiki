# Features
1. Richer console functionality
1.1 Proper parser
1.1 Rich syntax
1.1 Richer display
1.1.1 Display title, year, episode info, duration, rating etc. in listing (make configurable)
1.1.1 Order by name, year, duration, ratings, ...
1.1.1 When a directory only includes one media file (or one media file and a sample) and no other directories, display (and operat on) the media instead of the directory
1.1 Implement help system
1. Recognize media files
1.1 Create a database / cache of media
1.1.1 Retain information from web
1.1.1 Retain information on usage:
1.1.1.1 When it was added to database
1.1.1.1 Last update
1.1.1.1 Last playback time
1.1.1.1 Last playback position
1.1.1.1 When it was added to database
1.1.1.1 Last trailer
1.1.1.1 Last info
1.1 Obtain information from network in the background
1. New or improved functionality
1.1. Play whole directory
1.1. When operating (e.g. info, trailer, play) on a directory, 
1.1. Remember last playback position when user has stopped mid-way
1. Implement (REST?) API
1.1. Separate out the console client

# Issues
1. Rotten tomato now doesn't always match the right film. Need to compare the full results such as year to the film's year instead of just grabbing the first result from rotten tomato. 
1. 