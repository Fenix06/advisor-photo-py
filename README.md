# advisor-photo-py

Investment scammers use model photos. Check the face before you trust the pitch.

| | |
|---|---|
| Kind | Python API client |
| Widgets | AI and deepfake detector widget |
| Audience | people approached about investments |
| Referral code | `YOURCODE` placeholder |
| License | MIT |

## Setup

- [ ] `pip install -e .`
- [ ] Set `HOSTED_SEARCH_URL` and `HOSTED_API_KEY` from the provider's API docs.

```bash
python -c "from advisor_photo_py.client import HostedClient, normalise; print(normalise(HostedClient().search('me.jpg')))"
```

## Snippet

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Behaviour

A thin `requests` client for a face-search or OSINT API: rate limiting, retries with backoff, caching by image hash, and a `normalise` helper. I do not hard-code endpoints or response fields; set them from the provider's API docs.

## Limits

- Read the provider's terms and rate limits before you automate anything.
- Only search with photos you have the right to use.

## Links

- A hosted face-search site, if you want one: https://faceecho.com
- Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).
