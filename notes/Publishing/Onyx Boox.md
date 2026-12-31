---
tags:
  - sysadmin
---
## Calibre

- make sure `Books` folder exists on the device: Calibre will put the books there but won't create it;
- save template: `{author_sort}/{title}`

Each MTP device stores its own copy of the template and the destination folder.
Palma 3, Go 10.3, Go7, and Tab X are set to `{author_sort}/{title}` into `Books`.
A reader that has never been plugged in does not inherit that.
Until its entry exists, Calibre sends files as `{title} - {authors}`, with no author folder.

The old USB BOOX driver configuration was removed.
Current readers connect as MTP.
That driver ships inside Calibre and was not a separate plugin.

## Finding a book by Russian author or title

Send-to-device writes the real title and author into the EPUB.
The file and folder names are transliterated to Latin.
`Акунин, Борис/Декоратор (Особые поручения)` lands as `Akunin, Boris/Diekorator (Osobyie poruchieniia)`.
The Kobo driver keeps the Cyrillic names.
The MTP driver a current BOOX uses does not, and there is no switch for it.

Directory Mode lists those Latin folders.
A Russian search cannot find them there.

Scan Mode, the bookshelf icon, reads the metadata inside the file.
The search box matches the title or the author, and the sort list includes Author.
That sort is not in Directory Mode.

In Library settings:

- show the title from metadata instead of the file name
- keep `Books` on the scan path

The Android keyboard has a Russian layout.
This is separate from the Kobo firmware, which has no Russian keyboard.
See [[Kobo]].

Who reads which book is in [[Calibre]].
## Hacking
  - [Hacking](https://blog.tho.ms/hacks/2021/03/27/hacking-onyx-boox-note-air.html)
