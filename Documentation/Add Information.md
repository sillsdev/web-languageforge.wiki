The add information pull down menu provides several strategies to track and then add information to the lexicon to fill in gaps in the lexical data. These strategies include the following:

* Add meanings - This strategy looks for words that have no meanings and then presents the user with this filtered list of words so they can add meanings to each of the “undefined’ words
* Add grammatical usage - This strategy looks for works that have no grammatical category and then presents the user with this filtered list of words so they can add grammatical categories to words that are not in a category
* Add examples - This strategy looks for meanings without example sentences and then presents the user with this filtered list of meanings so they can add example sentences to meanings that do not have one.

# Add meanings
The add meanings task provides the user with a list of words that do not have meanings. There are two panes the navigation pane and the add meanings pane (see Add Information Add Meanings below):

* Add meanings pane
	* There will be two shadow bars and indentation on the right of the fields to show the levels of nesting (Word -> meaning)
	* Save button - when pressed the new meaning(s) are saved
	* Back and forward buttons - the back and forward buttons allow the user to go to the next word or previous word without a meaning
		* If there are no words before the current word then the back button is greyed out
		* If there are no words after the current word then the forward button is greyed out
		* Note that if the user has entered a new meaning and pushes the back or forward button it will be as if they have pushed the save button.
	* Delete word link - if the user presses the delete word link then the word is deleted from the lexicon
	* Word field - 
		* The word field will show up in the languages that the setup file denotes. 
		* Each field will start with a blue box identifying the writing system. 
		* The minimize button will collapse the languages to the top writing system
	* Meaning field
		* The word field will show up in the languages that the setup file denotes. 
		* Each field will start with a blue box identifying the writing system. 
		* The minimize button will collapse the languages to the top writing system
	* Part of speech
		* The part of speech will allow you to select the part of speech for the meaning
		* The minimize button will show or hide the part of speech field
	* Add another meaning link - the add another meaning link will create an additional meaning below the current meaning that the user can populate with data
* Navigation pane - The Navigation pane will allow the user to see the list of words without meanings This pane is composed of the following components:
	* Search field - enter the word to find it
	* Column label - “Word” with the language identify in a blue box to the left of the header text.
	* Word table - a filtered list of words that do not have meanings. The current word will be highlighted to show which word the meaning will be added to:
		* Note that pushing the back or forward button moves to the previous or next word
	* Column footer (shows which words you are seeing) e.g. 1 - 20 of 25
	* Word navigation - first previous, next and last - Will take you to the first word, previous word, next word and last word relatively
	* Meanings progress - bottom progress bar with a label “Add information X % Complete” which then also shows the percent complete in the bar itself.

*Add information and Add meanings*
![Add meanings](https://raw.github.com/sillsdev/lfweb/master/docs/design/V4/main%20page%20add%20information%20add%20meanings.png)

# Add grammatical usage
The add grammatical usage task provides the user with a list of meanings that do not have grammatical usage information. There are two panes the navigation pane and the add meanings pane (see Add Information Add Grammatical usage below):

* Add grammatical usage pane
	* There will be two shadow bars and indentation on the right of the fields to show the levels of nesting (Word -> meaning)
	* Save button - when pressed the new meaning / grammatical usage is saved
	* Back and forward buttons - the back and forward buttons allow the user to go to the next meaning or previous meaning without grammatical usage information.
		* If there are no words before the current word then the back button is greyed out
		* If there are no words after the current word then the forward button is greyed out
		* Note that if the user has entered a new grammatical usage or modified the meaning or word and pushes the back or forward button it will be as if they have pushed the save button.
	* Delete word link - if the user presses the delete word link then the word is deleted from the lexicon
	* Word field - 
		* The word field will show up in the languages that the setup file denotes. 
		* Each field will start with a blue box identifying the writing system. 
		* The minimize button will collapse the languages to the top writing system
	* Meaning field
		* The word field will show up in the languages that the setup file denotes. 
		* Each field will start with a blue box identifying the writing system. 
		* The minimize button will collapse the languages to the top writing system
	* Part of speech
		* The part of speech will allow you to select the part of speech for the meaning
* Navigation pane - The Navigation pane will allow the user to see the list of meanings without grammatical usage. This pane is composed of the following components:
	* Search field - enter the meaning to find it
	* Column label - “Meaning” with the language identify in a blue box to the left of the header text.
	* Word table - a filtered list of meanings that do not have grammatical usage filled in. The current meaning will be highlighted to show which grammatical information  the user will be prompted to add:
		* Note that pushing the back or forward button in the grammatical word pane moves to the previous or next word
	* Column footer (shows which words you are seeing) e.g. 1 - 20 of 25
	* Word navigation - first previous, next and last - Will take you to the first word, previous word, next word and last word relatively
	* Grammatical information progress - bottom progress bar with a label “Add Grammatical Usage X % Complete” which then also shows the percent complete in the bar itself.

*Add Information Add Grammatical Usage*
![Add Grammatical usage](https://raw.github.com/sillsdev/lfweb/master/docs/design/V4/main%20page%20add%20information%20add%20grammatical%20usage.png)

# Add examples
The add examples task provides the user with a list of meanings that do not have examples. There are two panes the navigation pane and the add examples pane (see Add Information Add Examples below):

* Add examples pane
	* There will be three shadow bars and indentation on the right of the fields to show the levels of nesting (Word -> meaning -> examples)
	* Save button - when pressed the new meaning / grammatical usage and examples is saved
	* Back and forward buttons - the back and forward buttons allow the user to go to the next meaning or previous meaning without grammatical usage information.
		* If there are no meanings before the current meaning then the back button is greyed out
		* If there are no meanings after the current meaning then the forward button is greyed out
		* Note that if the user has entered a new example, modified the meaning, grammatical usage or word and pushes the back or forward button it will be as if they have pushed the save button.
	* Delete word link - if the user presses the delete word link then the word is deleted from the lexicon
	* Word field - 
		* The word field will show up in the languages that the setup file denotes. 
		* Each field will start with a blue box identifying the writing system. 
		* The minimize button will collapse the languages to the top writing system
	* Meaning field
		* The word field will show up in the languages that the setup file denotes. 
		* Each field will start with a blue box identifying the writing system. 
		* The minimize button will collapse the languages to the top writing system
	* Part of speech
		* The part of speech will allow you to select the part of speech for the meaning
	* Example field
		* The example field will show up in the languages that the setup file denotes
		* Each field will start with a blue box denoting the language identifier
		* The minimize button will show only the top writing system
	* Translation field
		* The translation field will show up in the languages that the setup file denotes
		* Each field will start with a blue box denoting the language identifier
	* Add another example link - This link will allow the user to add another example to the meaning.
* Navigation pane - The Navigation pane will allow the user to see the list of meanings without grammatical usage. This pane is composed of the following components:
	* Search field - enter the meaning to find it
	* Column label - “Meaning” with the language identify in a blue box to the left of the header text.
	* Word table - a filtered list of meanings that do not have grammatical usage filled in. The current meaning will be highlighted to show which grammatical information  the user will be prompted to add:
		* Note that pushing the back or forward button in the grammatical word pane moves to the previous or next word
	* Column footer (shows which words you are seeing) e.g. 1 - 20 of 25
	* Word navigation - first previous, next and last - Will take you to the first word, previous word, next word and last word relatively
	* Grammatical information progress - bottom progress bar with a label “Add Examples X % Complete” which then also shows the percent complete in the bar itself.
*Add Examples*
![Add Examples](https://raw.github.com/sillsdev/lfweb/master/docs/design/V4/main%20page%20add%20information%20add%20examples.png)