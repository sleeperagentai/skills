# async-jobs-and-sse-go

A pattern for long-running work in Go HTTP services: write endpoints return 202 with a job id in under 200ms, and progress reaches clients over one per-workspace Server-Sent Events stream. Use it when building or debugging render, transcode or generation endpoints, or when SSE connections drop or events never arrive.

## Example prompts

- "Our POST /api/v1/renders handler in Go blocks for 40 seconds until the video is done. Make it return 202 straight away and push progress to the dashboard over SSE."
- "The SSE stream on /api/v1/events/stream closes after exactly 30 seconds behind our chi router. Find out why and fix it."
- "After I added the metrics middleware the events endpoint returns 500 'streaming is not supported'. What broke?"

## Example output

```go
func (s *state) handleRender(w http.ResponseWriter, r *http.Request) {
    p := principalFrom(r.Context())
    // Fast-fail first: 402 in a millisecond, before anything is queued
    if _, err := s.ledger.Reserve(r.Context(), p.WorkspaceID, quote.Total, "render"); err != nil {
        writeErr(w, errs.From(err)); return
    }
    rec := &renderRec{ID: newID(), WorkspaceID: p.WorkspaceID}
    s.renders[rec.ID] = rec
    go s.runRender(rec) // publishes render.progress on every state advance
    s.events.Publish(p.WorkspaceID, events.Event{Type: "render.queued", Data: map[string]any{"resourceId": rec.ID}})
    writeJSON(w, 202, map[string]any{"id": rec.ID, "status": "queued", "progress": 0})
}

// Router: SSE registered outside the timeout group
r.Get("/events/stream", st.handleEventsStream)
r.Group(func(r chi.Router) { r.Use(middleware.Timeout(30 * time.Second)); /* everything else */ })
```

```text
$ curl -w '[HTTP=%{http_code} TIME=%{time_total}s]\n' -X POST .../renders
{"id":"rnd_8f2c","status":"queued","progress":0}
[HTTP=202 TIME=0.012s]
$ curl -sN -b cookies.txt -H 'Accept: text/event-stream' .../events/stream
event: ready
data: {"workspaceId":"ws_41"}

event: render.progress
data: {"type":"render.progress","workspaceId":"ws_41","data":{"resourceId":"rnd_8f2c","progress":40}}

: keepalive 1764672015
```

*Illustrative sample, not a recorded run.*
