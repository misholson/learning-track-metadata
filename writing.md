# Writing the file without the app

[Home](index.md) · [Format reference](format.md)

## Steps

1. List the audio files in the folder, with their paths from the top of it. In PowerShell, from inside the folder:

   ```powershell
   Get-ChildItem -Recurse -File -Include *.mp3,*.m4a,*.aac,*.wav,*.flac,*.ogg,*.aif,*.aiff | ForEach-Object { $_.FullName.Substring($PWD.Path.Length + 1).Replace('\', '/') }
   ```

   On macOS or Linux:

   ```sh
   find . -type f \( -iname '*.mp3' -o -iname '*.m4a' -o -iname '*.aac' -o -iname '*.wav' -o -iname '*.flac' -o -iname '*.ogg' -o -iname '*.aif' -o -iname '*.aiff' \) | sed 's|^\./||' | sort
   ```

2. Group the files into songs and name each file's part.
3. Add playlists, and loops if you know the timings.
4. Check the file against the [JSON Schema](learningTrackMetadata.schema.json).
5. Save it as `learningTrackMetadata.json` in the top level of the folder.
6. Import the folder in the app, or sync it if you already have it.

## Checklist

The schema can't check these:

- Every `path` is a file in your list.
- No file is in two songs.
- Every loop set lists only tracks of its own song.
- Every `end` is after its `start`.
- Every ID in a playlist is a song's ID.
- IDs you published before haven't changed.

## Asking an AI assistant

Give it your file list and this:

> Write a `learningTrackMetadata.json` file for these barbershop learning tracks. Follow the format reference and JSON Schema I've attached exactly.
>
> - Copy each path exactly from my list, and list each file once.
> - Give each song and playlist a short unique ID. If I give you an existing file, keep its IDs.
> - Don't invent loop timings. Add loops only where I give you times.
> - Tell me about any file you weren't sure of.
>
> Working out songs and parts:
>
> - Compare files that sit together. What stays the same is usually the title, and what changes is the part. In `Lead Me On - Bass.mp3` the title is `Lead Me On` and the part is `Bass`.
> - A folder is often the song (`Shine/Bass.mp3`) or the part (`Bass/Shine.mp3`).
> - Write parts as `Tenor`, `Lead`, `Baritone`, `Bass` or `Mix`. Common short forms: `Ten`, `Tnr` or `T` is Tenor; `Ld`, `Melody` or `L` is Lead; `Bari`, `Bar` or `Br` is Baritone; `Bs` or `Bss` is Bass.
> - `B` alone can be Bass or Baritone. Decide from the other files of the song.
> - `Full`, `All`, `Quartet`, `Balanced`, `Blend`, `Tutti` or `Full Mix` is `Mix`. So is a file with no part word among files that have one.
> - `Bass Missing`, `Minus Bass`, `No Bass` or `Without Bass` is every part except the bass. Name its part `Bass (Missing)`, not `Bass`.
> - Words such as `Predominant`, `Dominant`, `Solo`, `Left`, `Right`, `Only`, `Track` or `Learning` say how it was recorded. Leave them out of the title and part.
> - Drop leading track numbers and file extensions from titles, turn underscores into spaces, and use normal title capitals.
> - Treat small differences in spelling or punctuation between files as the same song.
> - Any other part, such as `Descant`, keeps its own name.
> - Two files of one song shouldn't get the same part. If they would, ask me.

Attach [format.md](format.md) and the [schema](learningTrackMetadata.schema.json), or paste their text. An assistant working from file names can't hear the music, so check titles and parts yourself.
