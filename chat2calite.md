chat2calite takes an input file as a parameter and convert a CHAT file into CHAT-CA-Lite.

Symbols should be converted as follows (this list is a starting point for documentation):

* ◉loudness markers◉ should be converted into caps i.e. LOUDNESS MARKERS ([see issue](https://github.com/saulalbert/unixclan/issues/2))
    * within-w◉ord◉ loudness markers should be converted into within wORD caps.
* CHAT `<begin overlap delimiters> [>]` and `<end overlap delimiters>[<]` should be converted into CHAT-CA overlap delimiters ⌈ ⌉ ⌊ ⌋ ([see issue](https://github.com/saulalbert/unixclan/issues/3))
* [^ descriptions] should be converted into `((descriptions))`