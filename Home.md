Welcome to the 422-proj2 wiki!

**Meeting Notes:** 
Tuesday **10/27th**: Team established

Wednesday **10/28th**: Team thought of and committed to crossword puzzle topic

Thursday **10/29th**: discuss algorithm, issues, assignment requirements as they pertain to crossword puzzle

Saturday **10/31st**:  review algorithm issues, look at other crosswords, consider instructor's responses, prepare powerpoint for presentation 

Wednesday **11/4th morning**: partial-team meeting: discuss objectives of error-checker, if and how to determine validity of word added on both axes

Wednesday **11/4th evening**: resolve confusion in algorithm for determining possible letters per cell, prepare for and rehearse presentation. A word will be considered a valid addition if it fails to contain all 2-letter combinations that the entire word list fails to contain. The non-existent 2-letter combinations will comprise a python "dictionary" called "NonCombinations." As long as the word to be added at a given time is proven to not have a non-existent two-letter combination, it could be selected to be added into the puzzle. When deciding whether to accept a word, program will determine the given attempted entry to be invalid if any intersecting word contains a non-existent 2-letter combination.

**Friday 11/6th**: partial-team meeting: negotiate and modify cell and grid properties, why and how cell should store the possible letters it could hold


**Developer Logs**:

Week 1- establish grid, properties of a cell

others?

Week 2- modify grid, store each possible option of letter in a cell

Graham: word-finder


Wil: row/column chooser


Shoshanah: error-checker
Established python "dictionary" to contain all pairs of invalid 2-letter combinations. 
Wrote functions to loop through adjoining letters along one axis at beginning of word, then check for validity along whole row or column. Discarded.
Wrote functions for checking validity of a combination consisting of a given letter plus every other single possible letter for given cell before or after given letter

