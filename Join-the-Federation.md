Hello and thank you for your interest in indycast.  If you are a technical computer person, you can join the federation by reading below.

If you aren't, then feel free to donate and help us.

## Architecture

indycast works off of a federation of servers which download a radios webstream, archiving the audio for a given amount of time, and then crafting podcast xml files based on a descriptive url.

All of this is maintained by one script: `indy_server.py` and its configuration `indy_config.txt`

### Configuration
Here's an example `indy_config.txt`:

    callsign=kpcc
    mode=full
    stream=http://live.scpr.org/kpcclive/
    port=3499
    storage=/var/radio
    archivedays=7

There's two modes, full and on-demand

### Full

This system preemptively downloads the entire stream to disk 24/7 and then slices the files according to the podcast requests coming in.  The benefit of a full-archiver is that someone who just subscribed has historic content and can immediately listen to a historic episode.
 
Presuming a 128k web-stream, the requirements of a full-archiver are as follows:

 * ~50GB downlink/month for full-stream archiving
 * upstream depending on the number of subscriptions (a 1 hour show is ~ 50MB)
 * presuming 7 day archiving, ~10GB free

### On-Demand

This system registers an intent in an SQLite3 database when a request for a certain stream is received.  Then it downloads only the period of interest.  If a request for a previous intent doesn't come in in 45 days, the SQLite3 engine expires it and no longer records that region.

This model scales directly with the level of interest in a particular station.  The demands could be as little as 115MB a month if there is 1 user interested in 1 half-an-hour weekly show.

If there are overlaps or multiple people requesting the same asset, it is of course only recorded once.

Total requests exceeding 4 hours a day are extraordinarily rare so realistically, you can take the above numbers and divide by 6 to estimate the presumptive high-end.

## The stream

Generally speaking, any publicly accessible stream will do.  Most radio stations have a "listen live" button and then a link to listen with an external player ... that's probably the link you need.

## The server

You should pick a port and a storage point (`/var/radio/` is the default) then (todo: register it as a service). 