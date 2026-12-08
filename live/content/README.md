# Live game screenshot

The live viewer is [available here](https://for-development-work.github.io/live/).

## Publish from the machine running Godot

Requirements: Git, FFmpeg with the X11 screen-grab input, GitHub CLI (gh), and an X11 display containing the running game.

1. Authenticate once on that machine with `gh auth login`. The publisher uses the existing GitHub CLI session; it does not need a token in a script, command argument, or repository file.
2. Make sure `DISPLAY` points to the same X11 display as the game. The default capture is 512×512 from the top-left corner. Set `CAPTURE_SIZE` and `CAPTURE_OFFSET` if the game window uses a different location or size.
3. Run the script from your Project-01 checkout:

```bash
bash workspace/godot-example/tools/publish-live-screenshot.sh
```

By default it captures and publishes one frame every 10 seconds. Stop with Ctrl+C. To publish one frame only:

```bash
bash workspace/godot-example/tools/publish-live-screenshot.sh --once
```

To change the interval:

```bash
bash workspace/godot-example/tools/publish-live-screenshot.sh --interval 20
```

The publisher replaces image files in this directory with the stable `current.jpg` path and commits/pushes only when the image bytes change. It leaves this README in place. The webpage checks for changes every second, compares SHA-256 hashes, and swaps the displayed image immediately after the changed file is available from GitHub Pages. The browser page does not need to be reloaded.

## Latency and limits

This is periodic screenshot publication, not real-time video. Each update creates a Git commit and triggers a GitHub Pages deployment; deployment and CDN propagation may delay when the new file becomes available, even though the browser checks every second. Do not set a very short publishing interval: frequent image commits create repository history and deployment churn. For actual low-latency video, use a streaming transport rather than GitHub Pages.
