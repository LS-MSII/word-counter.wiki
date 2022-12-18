This exercise is divided into multiple **tasks** and will be developed incrementally. The aim is to **count words** given some **filters**. These filters can be simple filters or compound filters. Each task increases the difficulty and complexity of the exercise.

# Task 1

You must design a program that allows you to apply word filters to a text, the operation must be similar to that of the program that you will find in the following link: [Word Counter](https://wordcounter.net/). Remember that you must apply the concepts of (Efficient) Object Oriented Design. The result of calling the functionalities requested for each task must be printed on the screen. Apply for each task, at least, all the concepts learned up to that session.

Text:

> This is a cool text that serves as a test game for the word counter example. Don't make me a hyper-architect's design. I see you, arr!

The program must not wait for any input from the user and must display the results on the screen.

# Task 2

Word Counter should be able to count the words filtered from the text.

Total words: 26

Git branch/tag: `total`

# Task 3

Word Counter should be able to count the words filtered from the text.

The filters will be (in brackets the solution):

* Words that start with a vowel (8)
* Words with more than two characters (19)
* Keywords (7)
  * cool, text, make, a, arr.

Git branch/tag: `filters`

# Task 4

Word Counter should be able to count the words filtered from the text.

* (fc1) Count only the words that begin with a vowel and have more than 2 characters (2).
* (fc2) Count only keywords that start with a vowel (4).
* (fc3) Count only keywords that start with a vowel and have more than two characters (1).
  * Keywords: cool, text, make, a, arr.

Git branch/tag: `compound-filters`

# Task 5

Word Counter should be able to count the words filtered from the text.

* (fdsl1) Only keywords that do not start with a vowel (3).
* (fdsl2) Words that do not start with a vowel or that do start with a vowel but have more than two characters (24).