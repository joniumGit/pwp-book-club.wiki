# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. The application MUST provide a GUI for a user to control it. If you want to implement a machine-to-machine application please contact the assistants first.  If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

It is not mandatory to write code for test the application. Client testing would be considered extra work.</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
</ul>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 15 points)</strong>
</summary>

<bloquote>
You can get a maximum of 15 points after completing this section. More detailed evaluation is provided after each heading.
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
You can get a maximum of 1.0 points in this section:
<ul>
	<li>The clients purpose is clearly described: <strong>0.5</strong></li>
	<li>Description of the API client not just a GUI: <strong>0.5</strong></li>
</ul>
</bloquote>

</details>

---

See next section

### Functional requirements

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 2.0 points)</strong>
</summary>

<bloquote>
You can get a maximum of 2.0 points in this section:
<ul>
	<li>Diagram below presents the different use cases and they are correctly explained:  <strong>1.25</strong></li>
	<li>Description + diagram shows clearly what functionality of the API the client uses:  <strong>0.75</strong></li>
</ul>
</bloquote>

</details>

---

Take a look at the [state diagram](/pic/state_diagram.png), which shows the available link relations and the docs accessible from [hub link](https://api.jonium.dev) show detailed descriptions for them. The purpose of the application is to consume the whole api.

The application is a hypermedia client that consumes the whole API. The UI is crude (a mockup), but it allows the user to efficiently manage the api and all the resource in it. All navigational links are implemented (connecting resources), the client can handle all simple GET controls and some of the most standard editing controls (add, edit, delete). The CLI client can consume all the controls.

#### Use case

The GUI and CLI clients are catered towards managerial use of the api. In the current state they offer an efficient way to consume the api, but the UI needs work.


## Client design
### GUI layout

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools">http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 1.5 points in this section:
<ul>
	<li>Client layout present: <strong>0.5</strong></li>
	<li>UI is stetically pleasant: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---
#### Entry
[[/pic/entry.png]]

#### Edit pop-up
[[/pic/edit_view.png]]

#### Resource view
[[/pic/resourece_view.png]]

#### Collection view
[[/pic/collection_view.png]]

The created UI skeleton in the Python client illustrates the possible scenes available in the application.

The Right side of the application would be used for displaying resource (at the moment raw JSON) in a nice format.
It might be possible to implement some kind of HTML return for the backend to get a nicer view. The left side is used for displaying available controls. The controls view could be made prettier later too. The Controls view on the left is focused on navigational controls (GET) and any resource specific controls are displayed on the right.

Editing is handled by prompting the user for values to non-readOnly fields. This should be changed to a dialog that allows editing all of the properties at the same time.

Navigation is handled by double-clicking the available controls.

The current client implementation only handles simple navigational methods and some standard<i>-ish</i> editing controls (add, edit, delete).

### Screen workflow

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
	You can get a maximum of 1.0 points in this section:
<ul>
	<li>Workflow diagram available. Navigation is coherent <strong>1.0</strong></li>
</ul>

</bloquote>

</details>

---

Take a look at the previous sections.

## Client implementation

---
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests.</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 9.5 points)</strong>
</summary>

<bloquote>
	In this section you can get a maximum of 9.5 points.
<ul>
	<li>Instructions to set up the client and run the tests are provided in the <a href="doc/README.md">README.md</a> file<strong>: 0.5</strong>
		<ul>
			<li>this means there should be no undocumented extra steps in running the code/tests!</li>
		</ul>
	</li>
	<li>The code has clear structure and naming for variables and methods<strong>: 1.0</strong></li>
	<li>You have clearly marked which parts of the code are your own work and which is borrowed code<strong>: 0.5</strong></li>
	<li>Client is usable and navigation is coherent (no broken links)<strong>: 1.0</strong></li>
	<li>Demonstrate through a presentation or screenshots that your client fulfills the minimum requirements<strong>: 1.0</strong></li>
	<li>Client works as expected<strong>: 2.0</strong>
		<ul>
			<li>We do not find errors while using the application</li>
		</ul>
	</li>
	<li>The client uses a different API in addition to using your own API (i.e. finds additional information from somewhere else)<strong>: 1.5</strong>
		<ul>
			<li>For full points the client should utilize at least two different methods from the uniform interfaces OR utilize at least 4 differents API calls.</li>
			<li>For full points the functionality provided by the external API should be integrated in the client functionality and not as an incosistent addition.</li>
		</ul>
	</li>
	<li>The client is a true hypermedia client (if you are not using an hypermedia API you won't get these points): <strong> 2.0</strong>
		<ul>
			<li>this means that the client uses the hypermedia links to find URLs, uses forms from the hypermedia to form its requests, follows correctly link relations, workflow is mainly in the server, not the client... etc. If any of these aspects are not considered cannot get full points in this section.</li>
			<li>The ideal client is resistant to changes in the API because it only relies on information it gets from the API in runtime</li>
		</ul>
	</li>
</ul>
</bloquote>

</details>

---

Screenshots in the previous section

The CLI client can use the "set-user" control to do "authentication" and set a custom header to fill all user fields with their username e.g. review and club creation.

Example CLI output:
```
Welcome to BookClub CLI
No save configuration found
Input the BookClub Server URL: https://app.jonium.dev/book-club
Do you want to save the URL (yes/no/y/n): y

Model: https://app.jonium.dev/book-club/
Properties:
- message=Welcome To BookClub
- name=none
Available controls: 0-bc:books-all, 1-bc:users-all, 2-bc:clubs-all, 3-self, 4-bc:set-user, 5-bc:home, 6-REFRESH 1

Model: https://app.jonium.dev/book-club/users
Properties:
- items=4 items
Show items? (yes/no/y/n): y
Select item or none: 0-(testuser), 1-(testman), 2-(abcd-user), 3-(abc) 
Available controls: 0-bc:home, 1-self, 2-add, 3-REFRESH 2
Model: NewUser
Properties:
- username=('string', None)
- description=('string', None)
Input username(type: string): user
Input description(type: string): 

Model: ChangedModel
Properties:
- username=user
- description=None
Do you want to commit (yes/no/y/n): y

Model: https://app.jonium.dev/book-club/users/user
Properties:
- username=user
Available controls: 0-self, 1-edit, 2-delete, 3-collection, 4-bc:home, 5-REFRESH 
```

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Docs & Impl|Joni Liljeblad|2-3 Days|  