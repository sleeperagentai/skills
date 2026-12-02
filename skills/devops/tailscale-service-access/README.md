# tailscale-service-access

Works out the Tailscale MagicDNS URL for a service running on this machine so you can open it from another device on your tailnet. It checks the Tailscale connection, finds the port the service listens on, builds the URL and tests it.

## Example prompts

- "I have a dev server running on this Mac on port 3100. Give me a URL I can open from my phone over Tailscale."
- "Which services on this machine are listening, and which of them can I reach from my laptop through the tailnet?"
- "My Grafana on port 3030 loads locally but times out at its `.ts.net` address. Why?"

## Example output

```text
$ tailscale status
100.101.102.103  dev-mac  me@  macOS  -

MagicDNS name: dev-mac.tail1a2b3c.ts.net

$ lsof -i :3100
COMMAND  PID  USER  FD   TYPE  NODE NAME
node    4821  me    23u  IPv4  TCP  *:3100 (LISTEN)

The server listens on all interfaces (*:3100), so it is reachable over Tailscale.

URL: http://dev-mac.tail1a2b3c.ts.net:3100

$ curl -s -o /dev/null -w '%{http_code}\n' http://dev-mac.tail1a2b3c.ts.net:3100
200

Open that URL on any device signed in to your tailnet. If a service shows
127.0.0.1:<port> instead of *:<port>, it is bound to localhost only and will
not answer over Tailscale until you rebind it to 0.0.0.0.
```

*Illustrative sample, not a recorded run.*
