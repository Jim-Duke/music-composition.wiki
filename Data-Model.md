# Library
The Library is the base object.  It is comprised of a zero or more compositions and has the following attributes:
* title
* description
* slugBase
* compositionSlug

# Composition
A composition is a composition of music.  Logically a composition has one or more arrangements; but is allowed to have zero arrangements.  Such a composition is not really complete but is allowed to in the system to allow for incomplete compositions to exist in the library in the hopes to be made complete in the future.  It is comprised of the following attributes:
* title
* composer
* lyricist

# Arrangement
An arrangement is a particular orchestration/voicing of a composition.  It may have several SheetMusic attachments each with different layout and covering different voices (we may have sheet music for each instrument and the full score).  It is compreised of the following attributes:
* voices (array of voice types)
* description
* media