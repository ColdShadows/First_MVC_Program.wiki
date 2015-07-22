Q1: How does the application indicate that a movie is not found?

A: The function returns the ActionResult "HttpNotFound()".

Q2: How does the application confirm delete operations?

A: The GET method returns a view of the movie where you can submit httpPost the deletion. 

Q3: How do you create an Action Method whose name does not match the Action URL?

A:  One way to deal with this problem is to include a matching ActionName attribute for the method.