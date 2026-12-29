# personal-website

Built with [Zola](https://www.getzola.org) 0.23.6, a static site generator written in Rust.

## Preview

    zola serve --drafts

## Add a trip

1. Put JPEG or PNG photos in `photos/<trip-name>/`. iPhone HEIC files must be converted first.
2. Copy `content/travel/example-trip.md` to `content/travel/<trip-name>.md`.
3. Edit it, list the photos, and remove `draft = true`.

## Photo privacy

The published site only gets resized copies, with metadata (including GPS) removed.
The originals in `photos/` are still committed to the repository, so if the repository
is public, remove location data before committing:

    exiftool -r -gps:all= -xmp:geotag= -overwrite_original photos/

## Homelab diagram

`static/homelab/diagram.html` is a copy of a Claude artifact. It does not update itself:
replace the file when the diagram changes.
