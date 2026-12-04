# Private AI Trailer Maker — starter

This is the first browser-based UI foundation for the private long-video-to-trailer project.

## Included now
- Responsive dark interface.
- Local video selection and drag/drop.
- 5GB target-size validation.
- Creative defaults: AI chooses duration, no background music by default, contextual Telugu meme inserts, action-only suspense beats, cinematic cutaways and transitions.
- Clear status that no file is uploaded and no AI processing is running yet.

## Important engineering boundary
A static GitHub Pages website cannot by itself receive and process 5GB uploads or run a full AI video-analysis and rendering pipeline. The full product needs a resumable upload/processing service and a worker capable of scene analysis, speech analysis, clip selection, licensed meme retrieval and MP4 rendering. This starter deliberately does not fake those features.

## Run
Open `index.html` in a modern desktop browser. No build step is required.

## Privacy
Do not deploy this starter to a public repository if the repository itself must remain private. The file picker currently keeps the selected file local in the browser and does not send it anywhere.
