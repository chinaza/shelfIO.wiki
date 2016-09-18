Welcome to the shelfIO wiki!

Follow the sample index.html page to get up and running immediately

* To begin, pass in a JSON array containing the list of books in the following format:
**Books JSON array**
`{`
`id: string,`
`title: string,`
`img: string`
`}`

where
id = Unique ID of each book (Containing only letters and numbers)
title = Display title of each book
img = Book cover image URL (Dimension: 130px X 176px)

* As a second parameter, pass in the location of the shelf image relative to your current page 

e.g. `new BooksData(bookdata, './dist/img/shelf.png');`