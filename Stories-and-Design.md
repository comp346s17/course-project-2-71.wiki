Name: Phúc Nguyễn and Eloá França Verona   
Team name: **2.71**  
# Application name: 
# Politiká - “Affairs of the cities”

# Wireframes:

### Early version: Home page, advanced search page and event page
![Early_version](https://i.imgur.com/CepBtJb.jpg)


### Final version: Home page
![Home page](https://i.imgur.com/Jt8ypEe.png)
### Final version: Advanced search page 
![Advanced_search_page](https://i.imgur.com/UqUm1mZ.png)
### Final version: Event page
![Event_page](https://i.imgur.com/UbvjvIu.png)

# Mockup:
### Home page
![Home_page_mockup](https://i.imgur.com/kBgtgbw.png)

# Stories:
There will be five main pages that users interact with: home page, search result page, event detail page, create new event page, and profile page. Below, we will go over stories for each page.

**Home Page:**


- Log in:
  - As user clicks on the log-in link, a pop-up form appears, they can enter their username and password. Valid inputs redirects them back to their personalized homepage. Otherwise, an error message will be displayed in the log-in form. 
Create account:
As user clicks on the create-account button/link, a pop-up form appears. User can enter information to create a new account. Some information will be required and need to be in the right format. If user has invalid inputs, they will get error message in the form. Otherwise, once they submit a form, they will be redirected back to their personalized homepage.
- Advanced search button:
  - After button is clicked, a pop-up panel will show a list of major category of events, for example, Electoral events, Activist, City Council, Public Schools, etc. The user can check one or more categories and click on a button to search for events meeting those categories. The user will be redirected to a new page with search results.
Search bar & search button:
User enters text to search for matching text from event names/descriptions/etc. The user can click the search button or press enter to submit their query. They will be redirected to a new page with search results. When no event, an empty result page with grey text “No result” will be shown.
- Add new event button:
  - Logged-in user clicking this will be redirected to a page to create a new event. Guests will be prompted to log in or create a new account.
- Display of events on home page:
  - When guests visit the site, selected top events that have high participation and are coming up soon will be shown. If a user is logged in, instead of of the top events, they will be shown events they have said they are going to. If they have no events coming up, they will be shown top events. When there are no events in the database, grey text saying “Log in or Create an account to Add event” (for guests) or “Add event button to add event” (for logged-in users) will be shown. The user can click on the title of those events and be taken to that event page for more information. User, if logged-in, can also click on “I’m going!” button to add the event to their list of events and increment the count of people going to the event. Otherwise, they will be asked to log in or create account.

**Search Result:**
- In the search result page the user will see a list of events that match the search. If they click on an event they will be taken to the event page.
- If there are no results matching the user search, a message will appear stating that. Users can make a new search if they want to. 
- There will still be the search bar, advanced search, add new event, log in and create account, and home buttons similar to home page.

**Event Page:**
- Going to an event page, user will see name of the event, other descriptive information about the event. User can click home button or back button to create new search.
The user can click on the organizer name, they will be taken to the organizer profile page. The public view of a profile page can include name, affiliated organization, avatar image, list of event they organize or are going to.
- Media content section:
  - Users are show thumbnails of videos and pictures of the event, shared by other users. Users can click on a photo or video to have it shown in a bigger size. They can click on left and right arrows to navigate the media content.
Users can click a button “Add media” to add their own photos and videos. A pop up window will show up with two tabs. One for video and one for images. The tab image is the one that is already selected. An input form is displayed, with a button. If clicked in that button window will show up allowing the user to browse their computer files and select a image to be uploaded. In a second input form the user can input an URL path to an image hosted in a different website. The user can click a button to submit their content. If an invalid file type is selected or there’s an error retrieving the online image. the user will be shown a form error message. Otherwise they will be taken back to the event page. The video tab will be similar to the image tab but allowing users to upload/link video files rather than image files. If the user is not logged in they will be invited to log in before being able to add media content.

- Comment Section: 
  - If the user clicks in the “Add new comment” button, a textbox will show up and users will be able to type their comment. They can click on a submit comment button to submit their comment. If the user is not logged in, pop-up form appears, they can enter their username and password. Valid inputs close the pop up and the user can see the textbox to type their comment. Otherwise, an error message will be displayed in the log-in form. 
If the user tries to submit a comment with cuss words an error message will be displayed. 
- “I’m going” button:
  - Users can click on a “I’m going” button to confirm they intend to attend an event. When they click on the button, the button will switch colors to appear it has been selected. If the users click on the already selected “I’m Going” button it will go back to appear unselected. If the user is not logged in they will be invited to log in. 
If an user is looking at an event page they created, an edit button will show. If they click on the edit button they will be taken to the form version of the event, and will be able to edit its content.

**Create new event/edit existing event:**
- The user must enter and event name, description, time and location. They can also upload pictures and other media content. 
- There will be some categories that must be checked, and others that are optional to help querying and ensure that events are relevant to content of website

**Profile:**
- The profile page will include information on the user such as avatar image and user name. The user can on an edit icon next to each descriptive text or image on their profile page to edit it. If the content clicked contains text, it will turn into an editable text box. If the clicked content has image, an input field will appear to allow user to browse and upload an image from their computer. While editing each component of the profile, there is a button a user can click to change privacy setting. The button says “public” by default and switches between “private” and “public” when clicked.
Lists of names of all events the user has created or expressed interest in going to will be shown. They will be sorted based on date. User can click on the event name to go to event detail page. There will be a link to edit the event next to the event page which will redirects user to event edit page. 



