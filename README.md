# Rishith Chintala's portfolio

A subway-themed portfolio on a green cutting mat. The whole site is one file, `index.html`, with no build step.

## Adding photos and designs

1. Save each picture twice as WebP with the same file name: about 1800 pixels on the long side in `photos`, and about 900 pixels in `photos/small`. Remove the location data when you export.
2. Open `index.html` and search for `const events=`. Every picture on the site comes from the three lists that start there:
   - `events` is the events and photo shoots. Each event has a name, a date and its photos. The first photo is the big one, and an event with one or two photos gets a single row.
   - `posters` is the Designs section, with posters and logos.
   - `personal` is the photo diary. Each entry is one train car with its own theme, and its photos show in that car's window. The first is also the car's cover.
3. Add a line with the file name, without `.webp`, and what the picture shows:

   ```js
   photo('homecoming-crowd','Crowd at homecoming')
   ```

   Event photos are never cropped. If one isn't a normal 3:2 photo, you can add its shape, which is its width divided by height, such as `photo('name','what it shows',0.667)` for an upright photo. If you leave it out, the page works it out when the photo loads.

## Font

Inter Tight, in `fonts`, is used under the SIL Open Font License. The licence is in the same folder.
