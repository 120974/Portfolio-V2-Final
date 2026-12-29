# Rishith Chintala's portfolio

A subway-themed portfolio on a green cutting mat. The whole site is one file, `index.html`, with no build step.

## Adding photos and posters

1. Put the picture files in a folder called `photos`. JPGs about 2000 pixels on the long side are plenty.
2. Open `index.html` and search for `const events=`. Every picture on the site comes from the three lists that start there:
   - `events` is the event photos. Each event has a name, a date and its photos. The first photo is the big one.
   - `posters` is the poster designs.
   - `personal` is the photo diary. Each entry is one train car, and its photos show in that car's window.
3. Put the file's path in `src` and say what the picture shows in `label`:

   ```js
   {src:'photos/homecoming-1.jpg',label:'Crowd at homecoming'}
   ```

You can add as many events, posters, cars and photos as you like. Any picture without a `src` shows an empty frame, and a frame turns into a photo as soon as it has one.

## Font

Inter Tight, in `fonts`, is used under the SIL Open Font License. The licence is in the same folder.
