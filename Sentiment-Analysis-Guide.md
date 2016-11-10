#Abstract#
The analyzer.py file contains a class which, when used with a lexicon text file, provides a sentiment rating for a given text. At its essence, the TweetSentiment is a set of methods which perform a series of processing operations on the inputted string, then perform some statistical analysis of the raw sentiment scores.

The crux of the sentiment analysis is the polarity_scores method - this is the method which enacts the various methods of the TweetSentiment class in order to produce the desired outcome; a dictionary of four separate scores (positivity, negativity, neutrality, sentiment).

##Algorithm Constants##
`SCORE_INCREASE & SCORE_DECREASE` represent arbitrary score modifiers based on the use of preceding adverbs contained within the POSITIVE_DICT. They should be considered experimental, and likely to be improved and altered in the future.

`CAPS_INCREASE` is the valence scored modifier used when the tweet contains capitalized words, which are, in most cases, done for emphasis.

`EXCLAMATION_INCREASE & QUESTION_INCREASE` are also arbitrary score modifiers based on the usage of either punctuation mark. These should also be considered experimental, and likely to be changed in the future.

`NEGATION_MODIFER` works in tandem with the `NEGATION_DICTIONARY` in order to invert the sentiment score of a word which follows one of the negating words within the dictionary.

`PUNCTUATION_REMOVER` is just a regex function which strips the punctuation from a string.

`PUNCTUATION_LIST` is a list of commonly-used punctuation marks (we can probably add some more common ones)  

`NEGATION_LIST` is a list of negative words which will invert the sentiment score of the clause which follows them. If there are any contractions, both the form with and without apostrophe are included (because, you know, people sometimes neglect them consciously or not on Twitter).

`DEGREE_DICTIONARY` is a dictionary of English degree adverbs (courtesy of http://en.wiktionary.org/wiki/Category:English_degree_adverbs) which modify the sentiment scores of the words which follow them. The dictionary uses the words themselves as keys, and the values are either a positive or negative score modifier.

###Algorithm Methods###
`demo` This is just a little demo function to test out different tweets. If you want to try it out, call it in your function (or in main function of this file) and feed it a string, and it'll print off the various scores.

##Classes##
##TweetSentiment##
`Lexicon File`: NLTK loaded version of the `lexicon_done.txt` file.

`Lexicon`: A dictionary whose keys are all of the words in the `lexicon_done.txt` file and values are their polarity scores.

`Text`: A string of text which represents the content of a given tweet.

`Words and Symbols`: The list of potentially significant words contained in the tweet.

`Is All Caps`: A boolean that represents whether the entire message is written in capitals.

##Functions##

`convert_to_dictionary`: This function goes through the `lexicon_done.txt` file line by line and creates a dictionary object whose keys are the words, and values are their particular sentiment scores.

`polarity_scores`: This is the most important function, 

`sentiment_polarity`: 

`capitalized`:

`_contains_least`:

`_contains_never`:

`_contains_but`:

`negate`:

`alter_valence`:

`_punctuation_boost`:

`_exclamation_boost`:

`_question_boost`:

`_organize_scores`:

`score_valence`:

`normalize`:

`_word_punctuation_dictionary`:

`_word_and_symbols`:

`included_score`: `TODO`!!

#Potential Improvements#

###IDIOMS###

There's an opportunity to assemble a list of idioms and assign sentiment scores to them and have the algorithm check for them in the sentiment_polarity section.

###EMOJIS###

Need to look into how emojis are rendered when they are made into a dictionary object, because then we can add sentiment scores for them in the lexicon.

###LEXICON###

Through experimentation, I've seen that the lexicon is definitely lacking some pretty basic words (artful for example). We should look into how we can expand it responsibly, keeping the integrity of its scores intact, while also enabling the algorithm to widen the scope of its scoring.

###SCORE MODIFIERS###

The algorithm features a set of arbitrary constants that modify the sentiment score (i.e. the punctuation mark increases, the caps lock increase, etc.). We should look into whether there is an empirical way to obtain score modifiers with at least a strong basis than gut feeling.

In a similar vein, the POSITIVE_DICT list of degree adverbs can both be expanded and possibly made more accurate as well. As of right now, they all just give an arbitrary value of increase or decrease based on context.

###AUTO CORRECT###

A lot of people on twitter have a, um, liberal attitude towards spelling, shall we say. There are some Python packages that can autocorrect words, thus resulting in correct sentiment analysis.

###USER SCORES INCLUDED IN TWEET###

People will often say "great movie, 8/10", and we'd like to accommodate for that. We will likely put in a function that checks for that and weights that heavily in the sentiment.