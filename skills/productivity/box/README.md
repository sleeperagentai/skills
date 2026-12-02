# box

Works with Box cloud storage through the official Box CLI: files and folders, versions, sharing, search, metadata, and Box AI questions or extraction over files without downloading them. It also covers building Box-backed apps and webhooks with the SDK.

## Example prompts

- "Upload ./contracts/acme-msa.pdf to the 'Legal/2026' folder in Box and tell me the file ID."
- "Ask Box AI to summarize the renewal obligations and dates in Box file 1734509921."
- "Extract invoice number, vendor, total and due date from every PDF in Box folder 2981 and save them as metadata on each file."

## Example output

```
$ box users:get me --json --fields id,name,login
{"id": "30412277", "name": "Dana Ortiz", "login": "dana@example.com"}

$ box search "2026" --json --limit 20 --fields id,name,type,parent
[{"id": "298114560", "name": "2026", "type": "folder", "parent": {"id": "297700311", "name": "Legal"}}]

$ box files:upload ./contracts/acme-msa.pdf --parent-id 298114560 --json --fields id,name,size
{"id": "1734509921", "name": "acme-msa.pdf", "size": 482113}

$ box files:get 1734509921 --json --fields id,name,size,sha1,parent
{"id": "1734509921", "name": "acme-msa.pdf", "size": 482113,
 "sha1": "9c1f0e...", "parent": {"id": "298114560", "name": "2026"}}

Uploaded acme-msa.pdf (482 KB) as dana@example.com.
- File 1734509921: https://app.box.com/file/1734509921
- Folder 298114560 (Legal/2026): https://app.box.com/folder/298114560
Verified by fetching the file back: name, size and parent match.
No shared link was created, so only people with access to the folder can open it.
```

*Illustrative sample, not a recorded run.*
