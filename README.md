from nltk.tokenize import sent_tokenize
      |_ corpus to document

from nltk.tokenize import word_tokenize
      |_ corpus to word

from nltk.tokenize import wordpunct_tokenize
      |_ corpus to word including puncuators(, . !)


from nltk.tokenize import TreebankWordTokenizer
      |_ TreebankWordTokenizer is a class
      |_ full stop is treated along with the last word. only last full stop treated as different character
      |_ tokenizer=TreebankWordTokenizer()
         tokenizer.tokenize(corpus)

