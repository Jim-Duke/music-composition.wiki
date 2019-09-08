# Library
The Library is the base object.  It is comprised of a zero or more compositions and has the following attributes:
* title
* description
* slugBase
* compositionSlug
* composition[]

# Composition
A composition is a composition of music.  Logically a composition has one or more arrangements; but is allowed to have zero arrangements.  Such a composition is not really complete but is allowed to in the system to allow for incomplete compositions to exist in the library in the hopes to be made complete in the future.  It is comprised of the following attributes:
* title - the title of the composition
* work - the work identifier typically associated with the piece
* composer
* lyricist
* arrangement[] - List of the various arrangement of the composition.  There may be several.
* media[] - Various media attached to this composition.  Note that this should not include the sheet music which should be under an arrangement.
* link[] - Various external links associated with this composition.

# Arrangement
An arrangement is a particular orchestration/voicing of a composition.  It may have several SheetMusic attachments each with different layout and covering different voices (we may have sheet music for each instrument and the full score).  It is comprised of the following attributes:
* composition - the composition this arrangement is a part of
* voices[]
* description
* sheetMusic[] - Sheet Music attachments of the same arrangement.
* thumbnail

# Sheet Music
* arrangement - the arrangement this sheet music contains a part of
* voices[] - the various voices included in this particular sheet music
* notes - optional notes about this sheet music
* pdf - the Media object holding the sheet music image 