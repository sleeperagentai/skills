# gif-search

Searches Tenor for GIFs with `curl` and `jq`, and returns URLs or downloads the file. Use it to find a reaction GIF for chat or a doc. Needs a `TENOR_API_KEY` environment variable.

## Example prompts

- "Find me a thumbs-up reaction GIF for the release announcement. Give me five options."
- "Download the top Tenor result for 'celebration' as `celebration.gif`."
- "Search Tenor for 'facepalm', safe results only, and show title, URL and dimensions for the top three."

## Example output

No image: running this skill needs a Tenor API key. What the first prompt returns:

```
$ curl -s "https://tenor.googleapis.com/v2/search?q=thumbs+up&limit=5&key=${TENOR_API_KEY}" \
    | jq -r '.results[].media_formats.gif.url'
https://media.tenor.com/<id-1>/thumbs-up.gif
https://media.tenor.com/<id-2>/thumbs-up-approve.gif
https://media.tenor.com/<id-3>/good-job-thumbs-up.gif
https://media.tenor.com/<id-4>/ok-yes.gif
https://media.tenor.com/<id-5>/thumbs-up-nice.gif
```

The agent then lists the options and can embed one directly in markdown, `![thumbs up](<url>)`, or use the lighter `tinygif` URL for chat.

*Illustrative sample, not a recorded run.*
