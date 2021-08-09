# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
In this section we are going to evaluate also the project management


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 4.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 4.5 points after completing the Analysis and Reflection section.
</bloquote>

</details>

---

# Analysis and reflection

## Future Work

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Future work is provided and carefully thought out: <strong>1.5</strong></li>
</ul>
</bloquote>

</details>

---

First of all, the API needs to be fully implemented. After a full implementation, the next step should be to look into adding an authentication layer into the application to realize a completely functional product. At the current state it is not really feasible to use the API in the way it is intended as a stand alone application, but it could be used as a component of an existing API. Having an authentication layer would allow for more security and actually enforcing user identification. The API design is very simple and the underlying database is not complex either, so migrating to a slightly more complex or different design would not require a huge time investment

If the API is to be developed further the priorisation could be as follows:
- Complete the implementation
- Add Social features (Discussions, Friends, Leaderboards...)
- Improve user profiles (Personalization, Favorites, Icon, Blog...)
- Improve Clubs (Blog, Topics, Events...)
- Implement a mobile client

However the work required for these is quite high and the return of investment is not really there. Fully implementing the API and adding authentication would be worth the effort as it would make the project complete and then it would be a good learning resource for anyone doing similar projects.

## Lessons learnt

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of what was learned while working on the project <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

#### Time is money and well planned is half done

It is really hard to schedule enough time for a project like this with a full study schedule.


Having a group where everyone is experienced with the same languages and frameworks would be preferable. The tight schedule doesn't leave time for learning new frameworks or tools for the project so using familiar ones would be preferred. If the course would be taken again the first thing should be to agree on the tech-stack to be used on the project and **immediately** assign who-does-what.

Having a clear plan is a good thing to have. One saving thing for the project was that the plan for what the end product is was very clear, although the initial planned features were too much (drafts during planning included a lot), and a lot had to be cut (which is fine) to be able to realize a smaller version of the initial draft. Even the more limited version of the API didn't get fully implemented. Next time starting with a small API and doing it well would be better.

For a future group, finding a small and specialized topic would be good as it will allow narrowing the scope of the project more clearly. For this project, it was easy to try and design too many features (social) and then not end up implementing them. Finding a small and concise topic would allow delivering a fully functioning product. 

Having a three person team would be better than a solo/duo attempt if the person(s) in question are not full-stack developers. Having one person do the database and then go for the client while two people do the business logic on the backend would work better than two people scrambling to get everything done.



## Comments about the project

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of the easiest/most difficults parts of the projects <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

The hardest part of the course was actually finding time to do the coursework. During spring the time was limited by other courses and graduation and during summer work. It is regrettable that the time investment was way too small to complete the project in its original form. Maybe in a future course/project more in depth implementation could be pursued. All in all, considering the time investment and quality/quantity of output, the end result is satisfactory.

Splitting the work into modules was a good choice and allowed for an easier development process. Easiest part of the project was the database and the hardest part was implementing a client that conforms to HATEOS principles. One annoyance was that the MASON standard is not that widely implemented and that modules for it had to be developed for the project [Pydantic Models for Backend](https://github.com/joniumGit/PWP-BookClub/tree/master/code/python-api/bookclub/mason) and [MASON for Java](https://github.com/joniumGit/java-mason). Implementing a dynamic client was hard and the choice of language was perhaps not as good (Java). Going with a dynamic language like Python would probably allow for a faster development of the client, but the Swing UI in Java is really easy to do and the non-typed TKinter framework is not friendly to work with.


## Comments about the course

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Useful course feedback - what we should change, what we should keep: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

Course is good, the material and exercises are quite good too. Using python and Flask seemed a bit cumbersome at some points, perhaps looking into other frameworks would be beneficial, for example [FastAPI](https://fastapi.tiangolo.com/) allows for a faster start if one is not familiar with Flask and arguably allows for superior clarity through usage of [Pydantic](https://pydantic-docs.helpmanual.io/) models.

Personally (Joni), I would like to see introduction or usage of type hints in Python code on the course. Based on personal projects and work experience maintaining code without any types is quite a burden. Also, recommending a good IDE will make students life much easier, for example stuff from [JetBrains](https://www.jetbrains.com/) is quite good and **free** for university students.

The project was done with the final deliverable option, so no feedback on the meetings can be given, however the feedback received during the final evaluation (Spring) was very informative and professional. The exercises during the course are very good and should definitely stay there.

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Documentation|Joni Liljeblad|5 hours| 
