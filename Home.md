Welcome to the deepcuts wiki!

Original idea: Create a home webpage that allows users to search for movies and has a logo


DIAGRAMS!

Class Diagram:
[[https://github.com/mmendio2/deepcutsapp/blob/1d85df4d1c68996315e2ce10e702e2df908b8e25/resources/class-diagram-deepcuts.png]]

Use Case Diagram:

[[https://github.com/mmendio2/deepcutsapp/blob/1d85df4d1c68996315e2ce10e702e2df908b8e25/resources/use-case-deepcuts.png]]



The results page: it would be a page of all the results of the movie search, it would have a side bar of filters that can be used.

Diagram of the results page

actual results page

Possible extensions: extensions include have a logging feature that would be added to the home page when someone is logged in
having a random movie search(Google’s “I’m feeling lucky”)
having a list of the top ten movies that have been searched or popular movies that many people know about
Navigation of the code and descriptions

App.js- basic code for routing to the home page and search page

Home.js- creates the layout of the homepage, includes logo and colors, and also displays search bar

Search.js- After a movie is searched for via the search bar, it takes that movie and goes through the database and finds all movies that are within certain parameters based on the movies parameters itself. 
it sets the results into a new list that displays the current result on the search page
it updates to the new movie when the new movie button is pressed

Components:


SearchBar.js- 
it filters through the movie database based on what you have typed in search bar, only movies with the sub-sting will show up (handlefilter)
it displays the list into a seeable interactable table under the search bar (handleFilter)
it has the clear search button(an ‘x’) that clears the search bar (clearInput)
when an item in the list is clicked it brings you to the new page that displays the recommendations based on that movie (under the comment " // html ouput ")

api/routes/Index.js- renders both the home page and the search page