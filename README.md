# A Node liveness take on entrance watchlist alert

A small Node liveness project (JavaScript) for this. Flags anyone on a small watchlist at an entrance.

Each capture is checked against a short list; a hit alerts security rather than blocking the door.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Getting started

1. Run `npm start`. There are no dependencies to install.
2. Keep the liveness service running on port 8093.
3. Send a POST to /check with a JSON body like `{"image": "<base64 jpeg>"}`. This one has no web page.

## Files

- `package.json`
- `server.js`

## Worth knowing

There is no auth on this endpoint. Put it behind something before you expose it.

## Related

For the full pipeline there's a reference agent at https://github.com/faceonlive/idv-agent that does document, face and liveness together.

If the scores look strange, the SDK docs are the place to start.
