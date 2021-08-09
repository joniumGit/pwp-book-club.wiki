# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

In this Chapter you must describe JUST the RESTful API, NOT THE CLIENT. Remember that client and Web API should be totally decoupled.

<h3>Chapter GOALS:</h3>
<ol>
<li> Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API will be used in the project</li>
</ol>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 7.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 7.5 points after completing this Chapter. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful API description
## Overview
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the Web API briefly and comment which is the main functionality that it exposes to clients. Focus in the Web API not in the application which is using this API. Take into account that in the end, a WEB API is an encapsualted functionality as well as the interface to access that functionality. This section CANNOT include a description of an application or client that uses the API.  

Justify also why you want to implement this API. Comment why a developer would like to integrate this API into their application. Try to "sell" the API to your potential customers.

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] Clients using this service may implement applications similar to [...]“</em>


Remember: The general description IS NOT just a description of the functionality. Try to market your API to potential customers.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>1.75 points in this section</strong>
<ul>
<li>The description is clearly written and explains what the API is for: <strong>0.5</strong></li>
<li>The description includes a clear justification of why this project is useful. Why do you want to build this API:</li> <strong>0.5</strong>
<li>The description describes an API - not an application or client: <strong>0.75</strong>
<ul>
<li>This means that the description is written in terms of the functionality it makes available for clients, and internal working of the API</li>
<li> <em>tip</em>: don't think about human users when writing the description - think about machines </li>
</ul>
</li>
</ul>
</bloquote>

</details>

---

BookClub is a simple API for managing a small social platform for book readers. 
The API functions include user creation, personal reading statistics and progress tracking, book reviews, and social features in the form of user created and managed book clubs.

BookClub is useful for managing a small social platform which is designed with book readers in mind.
The API can be useful as a backend for a personal journal or as a platform used by multiple book lovers sharing their experiences.
The API could be used for local book clubs, libraries or schools for organizing and managing book reading events and discussions and promoting their services.

Clients using this service may implement applications similar to the sites [IMDB](https://www.imdb.com/) and [Rotten Tomatoes](https://www.rottentomatoes.com/).
The API provides basic CRUD functionality for all individual resources it provides. 
Hypermedia content is served as [MASON](https://github.com/JornWildt/Mason) and the entity relations in place provide a clear and simple way to navigate the API.
All resources are served with MASON controls pointing to other relevant resources, e.g. a Book linking to all reviews for it and clubs it's linked to. 
The API design aims to provide a complete description of every single resource in order to ease client development and API navigation.
All error messages are descriptive and the API itself is tested comprehensively to minimize any chance of unexpected error states.
Due to the HATEOS design the backend can evolve independently from the client, which eases the maintenance burden on any possible implementation.


## Main concepts and relations
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users. This section will be used in Deadline 3 to generate the list of resources. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows easily the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.5 points:</strong>
<ul>
<li>Concepts are named and described: <strong>0.5</strong></li>
<li>Relations among concepts is clear: <strong>0.5</strong></li>
<li>A diagram that shows relations between concepts is provided: <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---

#### The API is designed around an **User** entity that reads **Books**:
A **Book** represents a real-world book.
A **Book** has a short _handle_, a _full name_, an optional _description_ and the _page count_.
An **User** has a _handle_ and an optional _description_ and a collection of **Books** they are reading. 
For each book the reading status is recorded, books can be _liked_, _ignored_, and _reviewed_.
When a **User** finishes reading a book they can author a **Review** of the book.
A **Review** has an author (**User**), title, optional content and a 1-5 star rating for the **Book**.

#### The API also provides features to group users into **Clubs**:
A **User** can join a collection of users called a **Club**. 
A **Club** contains one or more **Users** and has a single or none of the members as the owner.
A **Club** can also link to any number of **Books**.
A **Club** is the basic unit used for any social features and in the future any added content such as discussions would be added here.


#### A diagram of the main concepts and relations:

[[/pic/api-diagram.png]]

## API uses
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients that could use your Web API. You must explain here which is the functionality provided by the client, and how use the Web API to implement this functionality.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.75 points)</strong>
</summary>

<bloquote>
In this section you can get a maximum of <strong>1.75 points</strong>
<ul>
<li>The client descriptions are written clearly and explain what they are for: <strong>0.75</strong></li>
<li>Descriptions outline what parts of the API each client uses, and how: <strong>0.5</strong></li>
<li>At least two more examples of clients are provided (1-2 sentences per client):<strong>0.5</strong></li>
</ul>

</bloquote>

</details>

---



:pencil2: *Write here your text*

#### Mobile Client
A mobile application could be implemented to allow an user to manage their book collection and clubs. The application would implement all user related functionality in the API. It has to allow the user to _add_, _modify_, and _delete_ their book collection and write _reviews_.
User should be allowed to browse clubs and manage their club collection similarly to the book collection.

#### Manager
A management application for administration could be developed which would allow modification of everything in the API. This application would allow creating an modifying multiple users, clubs and books. Reviewing reviews and comments should be included and could be used to delete inappropriate content. Also, administering the book collection would be important.

#### Viewer
A simple anonymous viewer application could be implemented to allow for reading reviews about books and viewing statistics about them.
The application would only implement the book listing and navigation features in the API, to allow an user to view books and their reviews.


## Related work
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of <strong>2.5 points</strong> in this secton:
<ul>
<li>The selected API is similar or related to the project topic: <strong>0.5</strong></li>
<li>The API classified correctly, and is described in terms of offered functionality: <strong>1.0</strong></li>
<li>An example of a client that uses this API is provided, explaining briefly what it does: <strong>0.5</strong></li>
<li>An additional API is provided <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---



:pencil2: *Write here your text*

1. Douban, a popular Chinese application. It has many functions, including rating and sharing ideas about books, movies and music. It also forms interest groups. Douban is implemented with RESTful API design. Clients can use different methods (GET, POST, PUT, DELETE) to manage the resources. Douban has a mobile client and a Website to consume its services. The website allows anonymous access to the services to provide an overview of the available content, akin to the third suggestion in section **API uses**, and the mobile application allows access to full features after registering to the service.

2. Goodreads [Goodreads API documentation](https://www.goodreads.com/api) is an American website and application using RESTful design. The concept is to record and share reading history and build a reading community. In addition, it also offers personalized recommendation of books. Goodreads provides a social platform for reading books. The service has both a web frontend and a mobile client, both offering services similar to this project and Douban. The linked API documentation is for Goodreads 3rd party API, through which they share book statistics and with authorization user statistics.

Both of the example APIs provide functionality centered around an user having their own collection of books/movies/music etc. The services expand on this concept by connecting users and thus adding features commonly found in social media, for example: friends. Both of the services allow for similar features as this project, but offer a more comprehensive featureset. It seems both of them use REST technology, however their design is not based on the HATEOS principle.


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Documentation|Zuojia Peng|5 hours| 
|Documentation|Joni Liljeblad|5 hours| 
