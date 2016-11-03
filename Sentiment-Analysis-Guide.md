#Abstract#
The analyzer.py file represents two separate classes which must be used in tandem, along with the lexicon text file, in order to provide a sentiment rating for a given text. The SentimentScorer is the more complicated class, representing a dictionary of scores for the text at its essence. The SentimentAnalyzer, on the other hand, is simpler, representing the tweet as a stripped down set of important words and symbols that the scorer can then work its magic upon.

In addition to these classes, we have 4 methods which, following proper abstraction, sit outside of the classes upon which they work. They are a set of score modifiers, most of which utilize the various constants which are declared at the beginning of the file. The crux of the sentiment analysis is the polarity_scores method within the SentimentScorer class - this is the method which enacts the various methods and the SentimentAnalyzer class to produce the desired outcome; a dictionary of four separate scores (positivity, negativity, neutrality, sentiment).

##Algorithm Constants##
SCORE_INCREASE & SCORE_DECREASE represent arbitrary score modifiers based on the use of preceding adverbs contained within the POSITIVE_DICT. They should be considered experimental, and likely to be improved and altered in the future.

CAPS_INCREASE is the valence scored modifier used when the tweet contains capitalized words, which are, in most cases, done for emphasis.

`EXCLAMATION_INCREASE & QUESTION_INCREASE` are also arbitrary score modifiers based on the usage of either punctuation mark. These should also be considered experimental, and likely to be changed in the future.

`NEGATION_MODIFER` works in tandem with the `NEGATION_DICTIONARY` in order to invert the sentiment score of a word which follows one of the negating words within the dictionary.

`PUNCTUATION_REMOVER` is just a regex function which strips the punctuation from a string.

`PUNCTUATION_LIST` is a list of commonly-used punctuation marks (we can probably add some more common ones)  

`NEGATION_DICTIONARY` is a list of negative words which will invert the sentiment score of the clause which follows them. If there are any contractions, both the form with and without apostrophe are included (because, you know, people sometimes neglect them consciously or not on Twitter).

`DEGREE_DICTIONARY` is a dictionary of English degree adverbs (courtesy of http://en.wiktionary.org/wiki/Category:English_degree_adverbs) which modify the sentiment scores of the words which follow them. The dictionary uses the words themselves as keys, and the values are either a positive or negative score modifier.

###Algorithm Methods###
`demo` This is just a little demo function to test out different tweets. If you want to try it out, call it in your function (or in main function of this file) and feed it a string, and it'll print off the various scores.

`normalize` This normalizes the valence scores of the text to be between -1 and 1, using a standard normalizing formula. The alpha is approximate max expected value (I think I did it right...).

`negate` This function determines whether the inputted text contains any words held within the `NEGATION_DICTIONARY`, or if the verb ends with "n't", or if the word "least" precedes a positive word. If any of these are found, then a boolean is returned which will determine whether the sentiment valence score will be inverted or not.

'alter_valence' This function checks whether the words which precede a given sentimentally valuable word will modify its meaning positively, negatively, not at all, or negate it entirely.

'capitalized' This checks to see whether a (or some) word(s) are capitalized. If none are capitalized or all, then it does nothing, otherwise, it amplifies the sentiment score of the given capitalized word (we assume that a person capitalizes for emphasis).

##Classes##
WORK IN PROGRESS
##SentimentScorer##

##SentimentAnalyzer##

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