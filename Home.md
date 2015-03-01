Welcome to the crosswords wiki!

To avoid misunderstandings and reduce comunication overhead, let's describe some basic concepts here:
- word - sequence of characters
- input - the set of words
- crossword - the matrix where:
 - word can be written only in one column or only in one row
 - we can write words from the input only
 - every word appears only once
 - there is no word which is not crossed* with other word
- width - number of columns
- height - number of rows
- area = width * height
- sidesDiff = |width - height| + 1
- wordsNumber = number of already written words
- rate = (area*diffSide)/wordsNumber




(*) definition of "crossed" can be added if needed