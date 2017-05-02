# Database Functions

* Add element: takes in a DatabaseElement and adds it to the database. Returns the id of the element in the database
* Get all elements: returns a list of all elements in the database. The list is sorted from primarily by highest rating to lowest, then alphabetically by the food's name, and then alphabetically by restaurant's name.
* Get all elements with query: returns all elements that match a given query. The query is given by the column to be looked at and the string that you want from that column. The query is case insensitive, and allows for partial matches in the data.