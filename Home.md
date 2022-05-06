Welcome to the deepcuts wiki!

deepcuts is a site that allows people to get movie recommendations based on a movie they like using Letterboxd data.

Original idea: Create a home webpage that allows users to search for movies and has a logo


# Diagrams!

## Class Diagram:

[[https://github.com/mmendio2/deepcutsapp/blob/1d85df4d1c68996315e2ce10e702e2df908b8e25/resources/class-diagram-deepcuts.png]]

## Use Case Diagram:

[[https://github.com/mmendio2/deepcutsapp/blob/1d85df4d1c68996315e2ce10e702e2df908b8e25/resources/use-case-deepcuts.png]]

# Possible extensions: 
Extensions include have a logging feature that would be added to the home page when someone is logged in
having a random movie search(Google’s “I’m feeling lucky”)
having a list of the top ten movies that have been searched or popular movies that many people know about.


# Description of Code
## Navigation of the code and descriptions

### App.js
Basic code for routing to the home page and search page

### Home.js
Creates the layout of the homepage, includes logo and colors, and also displays search bar

### Search.js
After a movie is searched for via the search bar, it takes that movie and goes through the database and finds all movies that are within certain parameters based on the movies parameters itself. 
it sets the results into a new list that displays the current result on the search page
it updates to the new movie when the new movie button is pressed

## Components:


### SearchBar.js- 
Filters through the movie database based on what you have typed in search bar, only movies with the sub-sting will show up (handlefilter)
it displays the list into a seeable interactable table under the search bar (handleFilter)
it has the clear search button(an ‘x’) that clears the search bar (clearInput)
when an item in the list is clicked it brings you to the new page that displays the recommendations based on that movie (under the comment " // html ouput ")

### api/routes/Index.js
Renders both the home page and the search page

# User Stories and current Task Board
[[https://github.com/mmendio2/deepcutsapp/blob/ecbe0a92251c1ec33e32e040dd1295ad010bdbc8/resources/user-stories-deepcuts.jpg]]
