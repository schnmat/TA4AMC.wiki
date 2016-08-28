**Movie Showings**

Users can get a list of movies that are currently playing at a theatre by asking "What movies are playing?". If the user has a preferred theatre saved then it will be used to search for movie showtimes, otherwise the skill will return a list of movies playing across all AMC theatres. The user can also specify which theatre to get a list of movies from, by adding it to their request (e.g. "What movies are playing at Esquire 7?").

Users can also get a list of movies playing on a certain day. For example: if you want to know what movies are playing at your theatre this Friday you could ask "What movies are playing this Friday?". Any weekday can be requested, including "today" and "tomorrow". If no day is requested, the request will default to "today".

Users can also get a list of movies that are coming soon to all AMC theatres by simply asking "What movies are coming soon?" Unfortunately there are no theatre/location specific functions available for this list.

**Movie Showtimes**

Users can get a list of times a movies is playing at a theatre. As with other requests, it will default to the saved theatre if none is specified, and a day can be specified but will default to "today".

The returning list of showtimes will be split in two lists, regular showtimes, followed by 3D showtimes. The response will specify when listing 3D showtimes by saying "...is playing in 3D today at..." or "...and in 3D at...".

**Movie Information**

Other information that can be requested about a movie is the synopsis, the run time, and the MPAA rating.