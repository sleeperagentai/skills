# airtable

Reads and writes Airtable bases through the REST API with plain `curl` and a personal access token. Use it to list, filter, create, update, upsert or delete records without an MCP server or SDK.

## Example prompts

- "In my Airtable base 'Content Calendar', list every record in the Posts table where Status is Todo and Priority is High."
- "Add these three tasks to the Tasks table in base appQ2Launch, and create the 'Blocked' status option if it does not exist."
- "Sync this list of contacts into the Contacts table, matching on Email so existing rows are updated instead of duplicated."

## Example output

```
$ curl -s "https://api.airtable.com/v0/meta/bases/$BASE_ID/tables" \
    -H "Authorization: Bearer $AIRTABLE_API_KEY" | python -m json.tool
  ... Posts (tblJ4mP0sts): Name, Status [Todo, Drafting, Published], Priority [High, Low], Due

$ FORMULA="AND({Status}='Todo', {Priority}='High')"
$ ENC=$(python -c 'import sys, urllib.parse; print(urllib.parse.quote(sys.argv[1], safe=""))' "$FORMULA")
$ curl -s "https://api.airtable.com/v0/$BASE_ID/Posts?filterByFormula=$ENC&maxRecords=20" \
    -H "Authorization: Bearer $AIRTABLE_API_KEY" | python -m json.tool
{
    "records": [
        {
            "id": "recA1b2C3d4E5f6G7",
            "fields": {"Name": "Launch announcement", "Status": "Todo", "Priority": "High", "Due": "2026-12-09"}
        },
        {
            "id": "recH8i9J0k1L2m3N4",
            "fields": {"Name": "Pricing page rewrite", "Status": "Todo", "Priority": "High"}
        }
    ]
}

Two posts are Todo and High priority: "Launch announcement" (due 9 Dec) and
"Pricing page rewrite" (no due date set). No "offset" in the response, so this is the full list.
```

*Illustrative sample, not a recorded run.*
