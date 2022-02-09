# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: 

The Guess-The-Location (GTL)-API offers the resources needed to play and administer everything related to game(s) of GTL. The GTL is used with client software, which can be for example a web browser in a desktop or mobile environment. 

In a game of GTL the player gets shown a picture of a random location, and they have a set time to figure out where that location is. The player gets more points the closer their guess is to the correct location. There are different possible game modes, but primarily the game asks for 5 different locations and then displays the total score, and gives the option of saving the score to a public high score table.

The resources needed in games, i.e., images and location data are manually provided by game administrators, and uploaded through an external admin portal of the API. This portal also enables other game-management related things, like high-score management. 

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: 

Client: The API returns to the home page this weeks leaderboard and All-time Leaderboard. The player can start a new game from the home page. When a player starts a new game, the API returns an image to the player the location of which the player is trying to guess. After 10 seconds (by default), a pop-up window will open for the player with an input field for the players guess. The player writes a guess in the input field, which sends it to the API. The API then returns information on whether the guess went correctly. By default, the user will have five different pictures to guess. At the end of the game, the user will be asked if they want to submit their score to a public leaderboard. If yes, they are asked for a three-character nickname, which will be sent to the API. Finally, the API returns the final result and ranking in the All-Time leaderboard.

Admin: The administrator logs in with his username and password to the portal. The API returns all game questions (locations and their images) to the administrators home page. The administrator can edit the questions by opening the question on a new page in the list. The modified information for the question is sent to the API. New questions can also be created from the admin homepage. When creating a new question, the administrator provides a picture of the location and the correct answer. When the administrator saves the question, the information is sent to the API. The administrator also has the option of inspecting played games through the leaderboard. This enables the admin to remove unwanted scores from the leaderboard. General statistics of played games is also available through the portal, containing basic statistics like average performance of players, image difficulty etc. 

<img src="uploads/Concepts_diagram.png"></img>


---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients or services that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: 

Client 1. Game client. The game client is the main way to use/play GTL. The client is accessed through a website with a modern browser, either in a desktop or mobile environment. The game client communicates with the API throughout the game; first by establishing a game, receiving pictures from the API, sending the players guess to the API, and so forth, until the the game is finished. At the end the user has the option of sending their score to the API, to be displayed in the front page of the client website.

Client 2. Admin portal. The admin portals main usage is allowing the uploading of location images and location data. Removing and updating location images and data is also possible. The portal also allows administrators to inspect played games and submitted high scores, if they suspect something. General statistics are also available.

Client 3. Spectator client. This client is a possible future add-on to the game client, enabling a user to spectate ongoing games. The spectator client receives real time information from the API.



## Related work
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



:pencil2: 

### [Google Places API](https://mapsplatform.google.com/pricing/#places)

The Google Places API a (CRUD) REST api that provides lots of different resources for fetching information about geographical places. It has functionalities for searching for places, fetching details about particular places, fetching photos of places and for assisting with autocompletion when searching for places.

The api can be classified as CRUD REST, because:

- There are identifiable resources:
https://maps.googleapis.com/maps/api/place/details/json?place_id=ChIJN1t_tDeuEmsRUsoyG83frY4&fields=name%2Crating%2Cformatted_phone_number&key=YOUR_API_KEY'
- It returns the state of the resource at the moment

### [Uber](https://www.uber.com/) 
Uber is one example of an app that uses Google Places API under the hood ([source](https://www.uptech.team/blog/mapbox-vs-google-maps-vs-openstreetmap)).

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Ch 1 | Miko | 3.5 h | 
| Ch 1 | Santeri | 3.5 h | 
| Ch 1 | Juho | 3.5 h | 
|||| 