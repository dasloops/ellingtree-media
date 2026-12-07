# Library

Books and journals published in full, page by page, kept together as they were received: each
book has a folder of its own, named for the book it becomes in the archive (`books/<library>/<slug>/`
there).

```
library/<library>/<slug>/<slug>.pdf      the book as received
library/<library>/<slug>/<slug>.txt      a text that came with it, as received (only some)
library/<library>/<slug>/pages/NNN.jpg   its pages, one image each, numbered in order
library/<library>/<slug>/thumbs/NNN.jpg  a small copy of each page, 160 pixels wide
```

The pages and their small copies are made from the PDF by the archive's
`node scripts/books/library.mjs pages <slug>`; the archive's site shows them, never the PDF, so its
build leaves the PDFs undownloaded (`scripts/media/fetch.mjs`). What each book is, and its contents
and transcription, are kept with the archive, not here.

Nothing here is a Gallery picture: a page chosen for the Gallery (a journal's cover) is filed in
`gallery/files/` under its record's id.

## The libraries

| Folder | What it is |
| --- | --- |
| `finley-ellingwood/` | The Finley Ellingwood Library: his *American Materia Medica, Therapeutics and Pharmacognosy* (1919) and 21 issues of his journal, *Ellingwood's Therapeutist* (1908-1915). Added 7 Dec 2026. |
| `finley-ellingwood/materia-medica-1919/` | The original, the eleventh edition, from the copy in the Wellcome Collection, London, scanned by the Internet Archive in 2019 (archive.org/details/b31352868); public domain. Its page 4, the Internet Archive's notice, is left out of the pages. |
| `finley-ellingwood/materia-medica-1919-moore/` | Michael Moore's edition of it for the Southwest School of Botanical Medicine, cut to its plant drugs. |
| `finley-ellingwood/therapeutist-YYYY-MM/` | Moore's editions of the journal's issues, each named for its date; five come with his text of the issue. The issue of January 1915 is numbered vol. 9, no. 2 on its cover. |

Michael Moore's editions are shared here as he shared them, free, with thanks, and with his credit
kept on every page.
