---
tags:
  - sysadmin
  - ebooks
---
## Two readers, one library

`~/Books/Calibre Library` holds the books Leonid and Nina both keep.
Calibre stores one metadata record per book, so who reads a book is not a second copy of the library.

Add two Yes/No custom columns.
Preferences, Add your own columns:

- lookup name `leonid`, column heading Leonid
- lookup name `nina`, column heading Nina

Check a book for one of us, for both, or for neither.
Leave the subject tags alone.
Those are genres.

Virtual libraries, from the virtual-library button:

- Leonid: `#leonid:yes`
- Nina: `#nina:yes`
- Nobody: `not #leonid:yes and not #nina:yes`

To load Nina's reader, connect it, switch to the Nina virtual library, and send from that list.
Calibre remembers which of those books are already on that device.
Reading progress stays on the device that has the file.

See [[Kobo]] for the Kobo author-name plugboard, and [[Onyx Boox]] for how a BOOX finds a book by its Russian author.
