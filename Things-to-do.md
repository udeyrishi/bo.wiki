##Things that might be worthwhile to research and/or integrate:

1. <b>Alchemy News API: </b>Alchemy API has a news source [API](http://www.alchemyapi.com/api/newsapi) that might be useful for dynamically supplying URLs, instead of starting with a CSV file.

2. <b>Watson Tone: </b>There is a [Watson tone analyzer API](http://www.ibm.com/smarterplanet/us/en/ibmwatson/developercloud/tone-analyzer.html), that might or might not be included as part of their Alchemy API bundle. It might offer some interesting insights that the other APIs don't.
 
3. <b>Emotion Deltas for reducing API usage: </b>Using the ```BoManager``` at runtime, we can run Bo repeatedly indefinitely. All the processed webpages' objects contain the last updated time stamps. Since, most of the webpages being analyzed don't change over multiple runs, you might not need to reanalyze them every single time. A dynamic analysis scheme might be useful, where if the scores for a webpage didn't change during 'x' runs, ignore this page for the next 'y' runs, and repeat. This will reduce the Alchemy API usage, and will reduce the runtime required to get to the <u>interesting</u> pages (see next point).

4. <b>Emotion Deltas for seeing changing emotions: </b> As an extension to the above point, if certain fields for some web pages do change, these values could be stored as a change-log, instead of just updating the previous values (store them in a timestamped dict, or tuple list, perhaps?). This way, the changing trends might be observable.

5. <b>Storing last run state: </b> If Bo is taken down for maintenance, you should be able to resume it starting at the web page that it was last processing. Currently, it just restarts from the CSV roots. This might work well with point (3).

6. The objects are currently storing their parent URLs (who redirected them), because we can. Can we use these in some way? Perhaps see which pages are important through [PageRank](https://en.wikipedia.org/wiki/PageRank).