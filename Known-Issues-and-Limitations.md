[Language Forge is no longer developed and is in maintenance mode](https://docs.google.com/document/d/1Op0ZEreOd2N1v8Yh85sxW0O5HgSEj8gBdBVITGdiw8k/edit).  We will continue to support existing Language Forge projects and we encourage all users to try [FieldWorks Lite](https://lexbox.org/fw-lite).

As with any piece of software, Language Forge has some known issues and limitations. We work hard to improve functionality and usability, but are unable to immediately address all known issues and limitations. For your reference, here are the known issues and limitations. Known issues and limitations may be addressed in the future. Some of the items below are labeled as **anticipated** to be addressed, or **considered** for being addressed.

### Internet required

Language Forge requires a stable internet connection.  If your internet connection is unstable and drops out frequently, the application may not behave.  You may need to refresh the page/application in order to regain functionality.  New entries or edits can be lost if the connection goes down.

### Team Editing

When a team is simultaneously editing a dictionary on Language Forge, **users are discouraged from working on the same entry at the same time**.  If they do, careful editing is required to avoid losing work or overwriting the other person's edits.  Within an entry, two users can theoretically edit different fields within the same entry and not lose work, however this applies only to text fields.  Because of limitations in the underlying technology, edits to list fields may be overwritten if users are simultaneously editing the same entry.  The only conflict resolution / merge algorithm is "last one in wins".  Updates are propagated to all connected users within 1 minute, usually less.  If two users edit the same field at the same time, only one person's data will survive the edit.

### FLEx Fields and Features Not Presently Available in LF
For all of the following, the easiest workaround will likely be to view and edit them in FLEx. This information will be saved in your project, even though it is not presently visible in Language Forge. If a header is in _italics_, it means that only the named fields in its section are unavailable. If it is not italicized, the entire section is unavailable. 

* _Main Entry_
    * Is Abstract Form
    * Morph Type
    * Environments
    * Stem Name
    * Dialect Labels (Entry)
    * Complex Forms
    * Components
    * Variant of
    * Publish Pronunciation In
    * _Etymology_
        * Preceding Annotation 
        * Source Language
        * Source Form (Called "Etymology" in LF): Only the vernacular field is supported- not the analysis fields.
        * Bibliographic Source
        * Etymology Note
    * Cross References
    * Import Residue
    * Date Created (LF records this but does not display it)
    * Date Modified (LF records this but does not display it)
* _Senses_
    * Reversal Entries
    * Dialect Labels (sense)
    * Complex Forms
    * Import Residue
    * Referenced Complex Forms
    * Subentries
    * Variants of Sense
    * _Example Sentence_
        * Translation Type
        * Reference
        * Publish Example In
    * Lexical Relations [Anticipated]
    * _Picture_
        * Image's file path at the time of its upload (LF documents this but does not display it.)
        * Publish Picture In
        * If sending and receiving, only images under 1MB can be used. 
* Variants [Considered]
* Allomorphs [Considered]
* _Grammatical Info. Details_
    * Inflection Class
    * Inflection Features
    * Exception "Features"
* Publication Settings [Considered]

For even more information on unsynced features, you can look at [this list](https://github.com/sillsdev/LfMerge/blob/6b599107a7e29cec4ac51ab1ea2a871552594518/src/LfMerge.Core/DataConverters/ConvertLcmToMongoLexicon.cs#L319) and [this list](https://github.com/sillsdev/LfMerge/blob/6b599107a7e29cec4ac51ab1ea2a871552594518/src/LfMerge.Core/DataConverters/ConvertLcmToMongoLexicon.cs#L448) in a commented section of the LfMerge codebase (Also, the lists immediately below them.)


<!-- 
example sentences https://github.com/sillsdev/LfMerge/blob/6b599107a7e29cec4ac51ab1ea2a871552594518/src/LfMerge.Core/DataConverters/ConvertLcmToMongoLexicon.cs#L532
pictures https://github.com/sillsdev/LfMerge/blob/6b599107a7e29cec4ac51ab1ea2a871552594518/src/LfMerge.Core/DataConverters/ConvertLcmToMongoLexicon.cs#L567
 --> 

### Send/Receive 
* **Only projects built on FLEx 9.0 or higher will synchronize.**
* Some types of FLEx custom lists will cause a project to go on hold in Language Forge. (See [Issue 976](https://github.com/sillsdev/web-languageforge/issues/976) for more information.) [Anticipated]
* Writing Systems are imported into Language Forge only on the initial Send/Receive of the project.  Further changes made to writing systems in either FLEx or Language Forge do not propagate via Send/Receive. 

### Apple iOS
While Language Forge runs on Apple devices, it is the least tested of the platforms in use and therefore may have additional bugs we are not aware of.
* Playback of audio recordings on iOS is broken.  [We are investigating the issue here](https://github.com/sillsdev/web-languageforge/issues/1791).

### Other
* A stable internet connection is required to use Language Forge [Anticipated]
    * Workaround: use FLEx to export your data for offline reference. Possibly to a PDF, or an app made with the Dictionary App Builder. 
* Language Forge does not support creating, editing, or removing custom fields at this time. Editing input and writing systems can now only be done in FLEx.
    * Workaround: These changes must be made in FLEx, and in synchronization with Language Forge. [Follow these instructions](https://github.com/sillsdev/web-languageforge/wiki/Creating,-configuring,-or-removing-custom-fields)
* Apparently missing entries: Rarely, it appears that entries are missing from the project. 
    * [Workaround guide](https://scribehow.com/shared/Fix_incorrect_entry_count_in_Language_Forge__vesjlAu0S7Gr-RkASEVjBg?referrer=documents) Language Forge will then reload all of the entries to your device from the database. You should now be able to see the missing entries. 


## Other Resources
[Click here to see the Release Notes](https://github.com/sillsdev/web-languageforge/releases) and learn how we have been improving Language Forge for you. 
