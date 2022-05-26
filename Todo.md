- ~~implement way for user to change discord developer applications so Discord can display "playing [gameName]" instead of "playing PS4".~~ **DONE**
   * ~~write guide on how to do this~~ **DONE** ~~but should make video guide as well~~ **DONE**
- ~~implement ~~secondary external file~~ method to hold all previously resolved gameNames so orbispatches and github do not need to be reached every time the program is closed and reopened.~~ **DONE**
- ~~change from using orbispatches to resolve gameID to name and image, to instead use tmdb api (refer to "Testing" project)~~ **DONE**
- ~~clean up unnecessary and bad code.~~ ~~rewrite PS4RPD.py now that better methods are known~~ **DONE**
- ~~release PS4RPD.py~~ **DONE**
    * once released, will have to remove ~~strikethrough~~ text, as well as write better instructions for how to use it (how to get external dependencies, etc).
- write up how the script gets its game names and images, as well as perhaps create diagram on how script works as a whole.
- go back through code and remove confusing import statements ('import x from y' when 'x' is not descriptive)
- go back through code and reword external file functions so the list variables are not recreated every time a new game is opened