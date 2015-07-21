Q1: Does the Search function use a GET or POST? Why?

A: The search function uses a GET method, because it doesn't alter the data in any way, only filters it.

Q2: How does the controller filter the movie results?

A: The Movie controller filters the movie results based on the query string given by the search box and drop box results.

Q3: How does the controller know if the user just pressed search (or looking at all the movies)?

A: The controller checks if the searchString is null or empty, and if it is then it returns the full list of movies.