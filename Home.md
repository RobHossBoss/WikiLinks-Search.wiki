## Wiki-Links - Wikipedia Graph Database Parser

### Motivation:

As an adaptation to [Godwin's Law](https://en.wikipedia.org/wiki/Godwin%27s_Law) and the internet meme of [Six Degrees of Separation of Wikipedia](https://en.wikipedia.org/wiki/Wikipedia:Six_degrees_of_Wikipedia), and after weeks of searching for an online tool to do the same, we decided to take on the challenge of indexing Wikipedia to create a graph model of the entire site representing the every article on the site and the internal links to other articles. With this data structure, our primary focus was to implement an algorithm to find the shortest path between two articles following only links to other Wikipedia articles.

### Purpose:

The purpose of this program, specifically, is to implement one major operation.
1. Searching Database Created From Wikipedia XML dump

### Audience

The program could be used to “cheat” in The Wiki Game and other such trivial pursuits. However, the idea has a certain curiosity factor that could entail users spending a few minutes searching for obscure and humorous paths. The idea has a great share factor. Should it be implemented online users would want to share the path they discovered online thus bringing more traffic to the application.
The database paired with a modified or different algorithm could be used to generate heat maps and info-graphics that explore statistics of Wikipedia as a graph theory problem.

### Nature of the Parser

Wikipedia provides a large XML schema for the layout and content of all articles on their site. This schema provides dedicated XML tags for article titles, body content and others. The XML does not provide a dedicated tag for links within the article. Links are indicated in the format:``[[article title]]`` and alternate forms that determine link and text displayed (e.i.``[[self-governance|self-governed]]`` refers to the article titled “self-governance” but the link text within the article is “self-governed”)
The parser creates a database using title and links that it gathers and associates from this XML dump. 

### Nature of the Database

The database has 3 tables:

##### Redirect

Some articles on Wikipedia don’t contain any text, instead they point to other articles which do. These articles contain a special XML redirect tag. All of these titles are stored in a separate table along with the article that they point to.

##### Articles

Articles represent pages in Wikipedia. This table contains the titles of each page on Wikipedia that don’t contain a redirect tag.

##### Links

Links represent connections between two articles. This table contains the primary key of two articles, the one for the page that the link is on and the one for the page that the link points to.

## Functionality:

Our program allows for people to perform a search on the names of all the articles in Wikipedia. Once the user identifies two articles, the program then calculates the shortest number of links that the user needs to click to get from the first article to the last one.

## Enhancement:

We started out thinking that we could extend the binary tree from Assignment 15: Animal guessing game by turning it into a binary search tree and using it to store and lookup information about articles when performing a search. However, we ended up using python dictionaries instead, since they have a slightly faster lookup and insertion time.

## Resources:

- [mysql.connector](http://dev.mysql.com/downloads/connector/python/)
- Sqlite3: included in Python by default.
- CElementTree: included in python by default
- MySQL
- Sqlite3
- Python
- Wikipedia (This may be the only case in my academic career where I get to cite Wikipedia)
