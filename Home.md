Welcome to the 422-proj2 wiki!

**Team Roles**

Graham: Build Master, Lead Architect Planner & Coder

Wil: Repository Manager, Middleman on explanations of algorithms and parts' cooperation

Shoshanah: Process Documenter, Schedule Manager, Word Nerd

**Coding Parts**

Graham: Grid, Word Finder, Dictionary access, main data structure (non-binary tree)

Wil: Row- and Column-chooser, heuristic function

Shoshanah: 2-letter-combination validity checker, HTML-writer


**Meeting Notes:** 

Tuesday **10/27th**: Team established

Wednesday **10/28th**: Team thought of and committed to crossword puzzle topic

Thursday **10/29th**: 1st meeting:
discuss algorithm, issues, assignment requirements as they pertain to crossword puzzle

Saturday **10/31st**: 2nd meeting:  
review algorithm issues, look at other crosswords, consider instructor's responses, prepare powerpoint for presentation 

Wednesday **11/4th morning**: partial-team meeting: discuss objectives of error-checker, if and how to determine validity of word added on both axes

Wednesday **11/4th evening**:
3rd meeting: resolve confusion in algorithm for determining possible letters per cell, prepare for and rehearse presentation

Friday **11/6th**: partial-team meeting: negotiate and modify cell and grid properties, why and how cell should store the possible letters it could hold

Sunday **11/8th**: partial team meeting: review grid modifications, review potential uses for 2-letter combinations, point out potential upcoming issues

Thursday **11/12th**: 
4th meeting: review each member's part, what it's supposed to do, how far the part is in completion, discuss how to integrate parts

Monday **11/16th**: Partial Team Meeting:
discussed problems with GitHub operations like commit, pull request; reviewed python dictionary data-structure built-in for-loop operation; briefly reviewed additional requirements for assignment beyond project construction

Tuesday **11/17th** 
5th meeting: Check how far each part is, determine what is left to do on each part, discuss integrating each part. Wil and Graham scheduled to work on integrating the next day via Discord screen-share. Briefly discussed presentation required for Thursday 11/19th, issues with GitHub pull requests, and reminders to do Group-Member Evaluations required by end of Wednesday 11/18th.

Wednesday **11/18th** Partial Meeting ~4:00: FIRST SUCCESSFUL RUN proving that algorithm worked at least on a 2x2 and 3x3! 

Friday **11/20th** Partial Meeting: Discussed Github unintended or unwanted files, briefly discussed information to include in README, ideas for plan for heuristics, reviewed idea for twist

Saturday **11/21st** Partial Meeting: Reviewed goals of and elaborated on plan for heuristic function, reviewed run-time as-is, delegated heuristic function to Shoshanah and Wil, while Graham takes on other ways to optimize and test

Sunday **11/22nd** Partial Meeting: Reviewed goals for heuristic function, began developing heuristics

Monday **11/23rd** Final official meeting: discussed issues with algorithm and Word Finder; tried to fix run-time issues 12+ hours straight beyond meeting, resulted in slight improvements in consistency and removing errors through 6X6 grid. Delete unwanted files and organize files in repository codebase.

Tuesday **11/24th** Final tying up of loose ends, continue improving algorithm, update Readme file  
 
**Developer Logs**:

**Week 1** (10/25th - 10/31st)- establish grid, properties of a cell

**Week 2** (11/1st - 11/7th)- modify grid, store each possible option of letter in a cell

Graham: Began work on WordFinder and expanded Grid file to use bitwise storing

Wil: Worked on the Row/Column chooser so our algorithm would know where to look to put the next letter.

Shoshanah: error-checker.
Established python "dictionary" to contain all pairs of invalid 2-letter combinations. 
Wrote functions attempting to loop through adjoining letters along one axis at beginning of word, then check for validity 2 letters at a time along whole row or column. Discarded.
Wrote functions for checking validity of a combination consisting of a given letter plus every other single possible letter for given cell 

**Week 3** (11/8th - 11/14th)- additional modifications and functions to Grid Class, demonstrate row/column chooser progress, 
additional functions added to error-checker

Graham: Finished initial WordFinder

Wil: 15x15 grid with same word repetitively

Shoshanah: modified functions for checking validity of letter combinations, added the flexibility of letter combinations to check for validity given first letter of 2-letter combinations and second letter of 2-letter combinations in opposite direction. 

**Week 4** (11/15th - 11/21st)- 

Graham: Collecting modules into AStar

Wil: Finished the code to identify possible positions left for words to go.

Shoshanah: wrote functions that will return which letters to change to 0's for letters impossible at certain cells, based on 2-letter combination im/possibilities. These go in both orientations- horizontal and vertical. Became confident and tested successfully Thursday 11/19th early afternoon.

Partial meeting Wednesday 11/18th that resulted in a functioning crossword! Graham and Wil took their separate pieces of code and combined them to make this happen. The integration went very smoothly due to prior mutual agreement on how they would ultimately fit together when combining them. Shoshanah joined the meeting when she was available and saw the result. 

**Week 5** (11/22nd - 11/24th)

Graham: optimizing A-Star, reducing run-time, reducing memory consumption, fixing issues with wordFinder

Wil: developing heuristic functions and tests 

Shoshanah: contributing to heuristics with letter-scoring function, worked on HTML file-writer 