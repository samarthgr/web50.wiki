Requirement of this project is already described in [README.md](https://github.com/samarthgr/web50/blob/master/project1/README.md)

## Technologies Used
* **FrontEnd:** HTML, CSS, Javascript, Bootstrap
* **BackEnd:** Flask, Python
* **DataBase:** PostgreSQL
* **Hosting:** Heroku

## Development Stages
* **Stage 1:** Developing the skeleton i,e. routes in application.py file with default html pages.
* **Stage 2:** Design and Development of Database.
* **Stage 3:** Developing Bussiness Logic for each route in application.py
* **Stage 4:** Developing FrontEnd and integrating it with BackEnd.
* **Stage 5:** Developing our own APIs.

## Stage 1
### Routes to implement
* **/register[GET, POST]** - To register new users
* **/login[GET, POST]** - Login for users
* **/logout[GET, POST]** - For Logging out of user
* **/search[GET]** - To search for relevant book, returns json of search results
* **/books[GET]** - Books page which has links to 10 Random books
* **/book/<ISBN_number>[GET]** - Details of the book.
* **/review[POST]** - To submit a review on particular book

> Home page will be book page.

## Stage 2
### Database Design

### Tables 
* **users** - Contains details of user like user_name, email, password_hash.
* **books** - Contains details of book like title, isbn_number, rating, author, publisher.
* **reviews** - Review submitted by user of a book. Contains details like user_id, book_id, review. rating. 