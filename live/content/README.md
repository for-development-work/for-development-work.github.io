# Live screenshot content

The live screenshot page at ../index.html displays:

- `current.jpg` — stable image path replaced by the uploader.
- The page checks the image every 2 seconds and adds a cache-busting query so browsers fetch the newest deployed image.

Binary publishing is intentionally not implemented by a direct Git/API base64 upload. Project-01's working guide requires binary payloads, including screenshots, to be transferred through a GitHub Actions artifact handoff. A supported publishing workflow is still required to move the captured artifact into this Pages repository.
