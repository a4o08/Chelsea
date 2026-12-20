# Roaming Wild Photo — homepage concept

`index.html` is a single-file prototype. Photos load straight from the WordPress media library
(`https://chelsea.dream.press/wp-content/uploads/2026/12/`). When that host is blocked (the Claude
artifact preview), each image falls back to a local copy in `photos/` with the same file name.
`photos/` is git-ignored; it only exists for the preview.

To add or swap photos, edit the `P` list in the script: file name, pixel size, journey, title, species.
`chelsea-portrait.jpg` is not in the media library yet — upload it there and point the About image at it.
