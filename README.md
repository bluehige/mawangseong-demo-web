# Mawangseong Web Demo

Public GitHub Pages build for the Godot web demo.

Demo URL:

https://bluehige.github.io/mawangseong-demo-web/

## Notes

- GitHub Pages deploys a validated Godot web export from a GitHub Release asset.
- Release assets avoid GitHub's normal 100 MB file limit for the generated PCK.
- Source development remains in the main project repository; this repository serves the public web build.
- The demo must be served over HTTP/HTTPS; opening `index.html` directly from the file system can fail in browsers.
