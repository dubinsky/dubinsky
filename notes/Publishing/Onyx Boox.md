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
Palma 3, Go 10.3, Go7, and Tab X connect as MTP.
That driver ships inside Calibre and was not a separate plugin.

## Picco

The Picco is a USB drive, not an MTP device.
Plug it in and choose file transfer.
The card mounts as `BOOX TILE`.
Books go in the `books` folder on that card.
On this machine that path is `/run/media/dub/BOOX TILE/books`.

Calibre does not detect the Picco.
Use Connect/share, then Connect to folder, and choose that `books` folder.

On the device button, choose Configure this device.
Save template: `{author_sort}/{title}`

That is one folder per author sort (`Last, First`), with the book file inside it.
Cyrillic names stay as they are in Calibre.
The MTP driver transliterates them.
This copy does not.

Select the books and send them as EPUB: Send to device, then Send specific format to device, then EPUB.
A book that is only FB2, or another format, is converted on the way.
Preferred output format is already EPUB.

On the Picco, open the author folder on the card.
The bookshelf stays one list.

Eject the folder device in Calibre, eject `BOOX TILE`, then unplug.

The booxtiles.com USB transfer rewrites the file as OPUB.
Sending from Calibre leaves the EPUB as it is.

## Finding a book by Russian author or title

This is how the Android readers find a Russian book.
The Picco keeps the Cyrillic folder name.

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
