
This page will contain sprint summaries in decreasing order from the most recent sprint down to Sprint 2.  
When authoring a new summary, begin it with a large (h1) header `#` and the name "Sprint X" then add a note  
below in plaintext indicating who was Scrum Master that week. For your individual summary, use a small (h3) header  
`###` followed by your name and enter your summary below in plaintext. The Scrum Master will author the overall  
summary below a medium (h2) header `##` and the title "host-me X". See below.
# Sprint 12  
Scrum Master: Louise  
### Jules  
This week I have made researches about how to cache images on Android studio. After that I was able to implement a caching method to have access to our favorites apartments when we are offline. I also changed all the display of the display apartments to separate the elements into different LinearLayout for the next implementation : the possibility to see multiple images of the same apartment when we click on it. I also makde changes for the consistency of the UI.  
### Louise  
This week was kind of difficult. I found out that we had a problem with the notifications when the app is on the background because the fonction that we use to go from notifications to activities was only called when the app is on foreground. I spend half of my week just searching for informations and trying a bunch of different solutions that didn't seemed to work but I manage to find a solution at the end of the week so now the notifications for call and messages are working well onbackground and on foreground.

### Nathan 
This week I worked on the UI of the wallet, for consistency of the app I used card views as the main model since it is used in other activities. I added some tests but the difficulty of this week was to refractor the legacy code that came from the previous UI and to refractor some class to include the new layout.

### Paul  
This week I fixed permission requests and answers on all fragments/activities. I added tests on fragments that launch an `Intent` and are waiting for a result to increase coverage. I also implemented the ability to share uploaded documents to apartment owners via the chat feature. Finally, I added the possibility to upload several images for the same apartment in the form when the user wants to rent his.

### Scott  
This week I finally addressed an architectural change that had been in our backlog for nearly a month. To make more cost-efficient updates to the owned-apartment view, I combined the `Apartment` and `Listing` data models so newly added listings could be directly inserted into the adapter. The change didn't take too many hours, but the slew of CI updates/ issues took and equal amount of time to address. After this, I continued to implement an adapter for owned apartments that supports deletion of owned listings.
## host-me 12  
(Louise)
# Sprint 11
Scrum Master: Nathan

### Louise  

This week my task was to be able to click on a notification to go to the Chat activity but I found out that it was rather complicated and I took a lot of time searching for things that didn’t worked. However I worked on anex tasks like not being able to send a null message and I also refactor/ modify my code in the chat activity so that now, you have one conversation per apartement you are interested in and not one conversation per user. I also manage to be able to click on a notification and then you go to the menu page but I didn’t have time to test that I didn’t interfere with the other notifications (like the notification for the call)

### Jules  
I have disabled the video call button when user is offline such that he is not able to call everyone and make the app crash. I also debugged the images in the recyclerView of the apartments : when we clicked on it we had a different image displayed. The favorite section has bugs too when we used the filters on the apartments, it added/removed some of them in the favorite section, I managed to fix this (important) problem. 

### Nathan
This week I worked on the improvement of the reminders, the description of the notifications for the reminders is more precise, it adds a precision of time left like for example : "expires in 1 week" and a precision of which document expires for example: "Your salary slips expires..."
notifications are shown for all documents. Also, when changing a date of expiration, it automatically remove the previously scheduled notifications.
### Paul  
This week, I focused on the code as a whole. I re-read the code, fixed some small bugs I encountered and identified the bigger ones that we'll have to fix, I reformatted and cleaned up some parts of the code. Finally, I spent most of the time adding tests to increase the coverage of the application to make sure it works as expected. I reached 90% coverage!

### Scott  
About halfway through the week, I realized my task of creating a new fragment and adapter to view the apartments created by the logged in user would be too large to finish by the end of the sprint, so I focused on finishing some of my smaller side tasks. I fixed the owner view to update immediately when  a user adds a new apartment, disabled the add form when lacking a network connection, and moved the logic of checking the network status into a utility class.
## host-me 11  
(Nathan)

# Sprint 10  
Scrum Master: Paul  

### Louise  
This week was really great for me. I manage to do small pull requests and structure my work for easily. I solved a really anoying problem with the chat, when we wanted to send a message via the contact user of the appartement. I restructure my call to the database using a user manager that allows me to not use tasks anymore that caused some problems and restricted me in writting code. I also implemented the notifications of new messages, based on what Jules did for the code. For next week I have to code the fact that we are send to the chatActivity when we click on the notification and also the profile/contact page when we click on info in the chat.
### Jules  
This week I managed to fix the back buttons actions and remove the ones we created to use only the one of the device. The back buttons actions were not logics. I created errors messages to display to the user when he enters some texts or does an action, such that he knows what he is doing wrong depending on his actions. I also changed all the calls to the database since it wasn't consistent between the different parts of the code. 

### Nathan  
This sprint I was working on the reminders for the expiration date of the documents in the wallet. Since in-app messaging was not working great, I decided to refractor what I was previously doing and insted use notifications and scheduled ones. I manage to implement it and it works well. I also did some test to have a 100% coverage on my PR.

### Paul  
This week I have set up a rating system for the apartments. So, when a user visits an apartment, he can give notes for each part and come back to the apartments he has bookmarked for example to change a note according to more recent visits or to make his final choice according to these notes. I also corrected a part of the user interface because there were some problems due to other PR.

### Scott  
This week went rather well. I only implemented a small partial feature, but it took very little testing/ adjustment to get it working and merge-ready. I ran into some testing issues on the CI when creating my PR, but after removing any interrupt-invoking methods, the tests worked once again. Next I'll just need to add some live updating/ view notification, and then I'll have the much larger task of implementing a new editable UI and view adapter.
## host-me 10  
(Paul)
# Sprint 9 
Scrum Master: Jules

### Louise
I started working on sending notifications when we receive a new message but my work was not effective at all and I was not able to push anything on the master which I regret. My PR was way to big with some bugs I didn't find any solutions + I had a midterm on Friday so I wasn't able to work as effectively as the past weeks. I will do better next week.

### Nathan 
I worked on the tests for the expiration date and the reminders. I achieved 100% coverage on my PR! I had some trouble with the implementation of the reminders, for the moment it doesn't work but I will try to fix this issue next week.

### Paul
During this sprint I initialized the GPS on the application and added an option to filter the apartments around the user's location within a radius that he can define as he wishes.
I also helped jules to debug his code for the implementation of video/audio calls with Agora.

### Scott  
I finished writing my tests for the add form, and spent a couple hours debugging differences in test results between my local environment and the CI. In the process, I moved all of our tests that don't use UI components or external dependencies into a unit testing directory. Despite using every UI component in the tests - and therefore using all of the fragment's methods - this did not achieve complete code coverage, so I will continue to add some tests that take different execution paths to try to understand the CI's evaluation of the testing.
### Jules
I had a bug in the previous version of the call feature, the display was ok, the notifications too but the user couldn't see each other on the phone. Since I don't have an android device to test if it is working it was hard, but Paul helped me on that. Finally I managed to find the bug. The video call is now functional. I also implemented the possibility for the user to stay online until they log out. I also had to fix a bug on the CI to test the calls.  
## host-me 9
(Jules)

# Sprint 8 
Scrum Master: Scott
### Jules  
This week I worked on the call from user to user/owner. First of all a button is available in the chat activity. When you click on it you join a room and it sends a notification to the concerned user. This called user can join this room.
I implemented the video, microphone necessary for a call. I also implemented notifications such that a user is aware that somebody wants to call him. When you click on this notification you join the call.  
### Louise  
This week I worked mainly on resolving some problem with the conversation feature and doing tests for this feature since it is a big part of the code and needed coverage. I did not know how to use the emulated firebase correctly at first and some features didn"t worked like supposed to but Paul explain to us how it worked and I was able to do most of the testing. The problem with the message not showing when send via the appartement page is now resolved (some problem with the infos put in the extra for the Intent of chat) but now, I have to check the linking between appartment and chat because there is some bug with my new implementation of conversations. I will do this next week, with the implementation of push notifications.

### Nathan
This week I worked on a feature that when adding a document in the wallet, the user can pick an expiration date (added through a calendar option) and the date is link to the sepecific document. This feature will have later a purpose of tracking documents for the user and to remind him that he need to re-update his documents. In this feature, I had some trouble with the testing so it will be one of my tasks next week.

### Paul
This week I set up a street view on the location of each apartment and I reorganized the CardViews to choose between map and street view. I implemented a feature that allows you to turn 360° around the street view using the rotation sensor of the phone. Finally, I added the possibility to choose a university when creating the account and so a marker is added on the map to see the distance between the apartment and your university. A button has also been added to open the map in the Google Maps application and allow the users to check their daily route time.

### Scott  
This sprint I finished the new UI of the add form and spent a looong time fixing the behavior and merge conflicts so I could finally push it to the main branch. Because I am still writing tests to reach adequate levels of coverage, the change has not yet been incorporated, but the feature itself is complete. Nearly 4 hours of my time were devoted to setting up the test dependencies, issues with connecting my personal mobile device to Android Studio, and preparing demo material.
## host-me 8
This sprint we were able to merge 5 PRs, and with the addition of features that adequately utilize some device sensors, we've met all of the project requirements. Now we'll turn to cleaning up existing code and adding some more usability to the current features.


# Sprint 7  
Scrum Master: Louise  
### Jules  
This week, I added a favourite button on every apartments in the recyclerView such that a user can like apartments. A user can see its favourite apartments he liked in the favorite category. I also implemented the backend of this functionnality, when a user likes apartments, there are saved in the database. I added the saved state of the buttons such that when a user log out or close the application, its choices are saved and will be displayed as before when he will login again. The last part was to link the recyclerView and the favorite category. When a user removes an apartment in its favorites, the recyclerView is updated to uncheck the corresponding apartment in the recyclerView and vice versa.

### Louise  
This week, my task was to add recent conversations in the messages menu and be able to click on a recent convo to switch from the message menu to the chat activity with the choosen user. For this task, I created a new collection on the database called conversations, to store the receiver and sender uid and the last message send (to be able to see it on the message menu). the task in itself was pretty feasible for this week but I accountered some difficulties/ bugs that took me a lot more time than expected. One of the main problem was the fact that i wanted to send data on the firebase but this particular data was not yet retreived (using Tasks) so the field on the database was always null. I didn't have the time to make proper tests so I will extend my task for next week sprint. I also did the new host me logo!

### Nathan
This week was very complicated because of midterm exams and also a bachelor project presentation ; I had to prepare those and because of that my schedule was completely disturbed. However, I still manage to correct some unwanted behaviors and improve the design aspect of the profile page.

### Paul
During this sprint, I implemented the Google Maps api on both the Google Cloud Console and the android project. I added a map centered on the apartment location on each CardView when clicking on an apartment and added two position markers (one on the selected apartment location and one on the university location). The user can zoom in, move around and open the map in the Google Maps application.

### Scott  
With midterm exams on both Monday and Tuesday, all of my weekend time and those two days were consumed by test preparation, leaving me only Wednesday and Thursday to do development. Still, during that time I was able to implement the functional changes required of the add form. Now I just need to add the aesthetic/ maintainability updates, which I should be able to do this holiday in place of the usual sprint meeting.
## host-me 7  
(Louise)
# Sprint 6
Scrum Master: Nathan

### Jules  
I changed all the main display to be able to scroll between the categories and avoid loading data from firebase every time we changed the category. 

### Louise  
This week task was being able to send and receive a message in the chatActivity I created last week. the messages are stored in firebase. Spend time on a silly error that could have been resolved sooner so I had less time to implement tests which I will improve for the next sprints.

### Nathan
This week I implemented the fact that we can add a profile picture in the database, however there are still some refactoring that I need to do.

### Paul  
This week I finished setting up the firebase emulator, added the tests to reach 80% coverage and fixed some display bugs and add a beautiful logo.

### Scott  
While I continued refactoring the add form this week, much of my time went into resolving conflicts between the parallel developments of apartment objects. The merge conflicts weren't too bad as the two representations primarily use/ interact with different files, but the behavioral conflicts were plentiful. When the first version of the form went in to the main branch, these issues were all resolved.
## host-me 6
(Nathan)

# Sprint 5
Scrum Master: Paul
### Jules  
I implemented the filters to be able to choose more precise apartments, there is a search filter for street name, NPA, etc..., and 2 range bar for the price and area filters. I added the possibility to contact the owner of an apartment. And finally, I added the possibility to click on every apartment to see more details about it. 
### Louise  
This week was a good week in the sense that I knew exactly what I needed to do and had a good structure for all the steps. 
I did mostly the UI of the chat page, with the ability to click on a contact to be transfered to this said page. Overall the workflow was great and everything was merged by thursday. Next week I will continue with the chat by implementing the firebase and finally be able to send messages.

### Nathan
This week was nice but I did not manage to do everything I wanted, I implemented the image uploading from camera and gallery but I was not able to upload the image on the database. Since I seperated it into tasks, it was great that I could still do a PR for the first part.

### Paul  

### Scott  
This sprint was very rough for me since a minor infection from the week before intensified, causing me to lose a lot of time to seek treatment. I implemented a first draft UI for the apartment form which I will be renovating this coming sprint. The current version can submit a complete apartment document to Firebase but does not yet do data validation or image upload.
## host-me 5
(Paul)
# Sprint 4
Scrum Master: Jules
### Jules  
This week I implemented the scrolling view to see all the apartments. When you log in you have access to apartments. I also implemented the function such that every time a person signUp into the app, we have his information on the database of Firebase.

### Louise  
This week task was implementing the chat feature! I spent halk of the week documenting myself and finding ways to implement it. Because I didn’t know exactly how I was going to make it, my task in the sprint backlog was no really precise and is going to take a lot more time than the average 8 hours per week. Now I can separate tasks more precisely I will do better for the next Sprint. This week, I set up the Firebase cloud messaging and a lot of useful fragments/ classes to display users. 
I will continue on the chat feature next week.

### Nathan
This week I worked on the profile page I manage to  finish it but it tooks almost 2 full days. Next week I should estimate better the time of a task.
### Paul  
This week I cleaned up the tests that called the api in the master to avoid problems with the CI. I started to implement the wallet: the user can import his residence permit document, change it and download it from any device on which he is connected. So the documents are accessible from any account and are never lost.
### Scott  
This sprint I worked on the form for creating apartments from the Add pane and added more functionality to the container class for apartment data. I wasn't able to make a large amount of progress on the UI as this is my first issue implementing UI features and another group project demanded most of my time this week. I still need to work out the handling of some Firebase data types that aren't native to Java, but my focus for now is on the many UI components needed for the form. 
## host-me 4
(Jules)
# Sprint 3
Scrum Master: Scott
### Jules  
I fixed the issue with the CI. I have implemented the possibility to change your password in case your forgot it in the login page with a link sent to the address mail. I also implemented tests for my implementations and reach a high coverage. And I made minor changes for cleaning the code, enable button and some other stuff like that. 

### Louise  
I managed to merge the bottom bar menu feature with the main with CI and android tests passing. I also started to document myself for the new feature that I need to implement for sprint 4

### Nathan
This week, I worked on the pofile and the fact that the user can change his display name and email address. I almost finished but I still needed to writes more tests in order to have  better coverage.

### Paul  
This week I finished the authentication part (email/password creation and login) via the app's registration form and merged it on the master branch. I linked the main menu when the user logs in (so that he arrives on the right fragment of the application). I commented and tested my code to achieve maximum coverage and maintainability. I also helped Jules to debug the CI for the problem of displaying the buttons (so it works properly now).

### Scott  
At the start of the sprint, we added some requirements to the user story I was working on regarding access to apartment listings. I added these to my open issue and began working on it, but realized that completing it didn't contribute to completing the prior task, so I separated these into distinct issues and finished working on defining apartment data in FireBase. The new requirements will be my task for the coming sprint.
## host-me 3
This sprint, we settled into the process for completing issues and incorporating new features into the main repo. Jules, Louise, Nathan, and Paul all merged visible updates into the app, implementing login/ authentication, a navigation menu, and an editable profile page.

We discovered a need to break up our current tasks/ issues into smaller components for better visibility of our progress and so each member doesn't seem to have an insurmountable weekly workload.

# Sprint 2
Scrum Master: Louise
### Jules  
I made the design and implementation of the logIn page with the possibility to register or log to the application, the design and implementation of all the questions for the user to register. Many troubles with the CI and the tests ! It is ok locally but not on Cirrus.
### Louise  
I managed to implement the bottom bar menu with the different fragments to access all the different features of our app but didn't have time to merge it on the main branch because of many issues with the CI and test coverage
### Nathan  
I did not manage to implement my tasks completely due to difficulties with the android implementation architecture and the understanding of the database.
In hindsight, I should have learn more on both of these architectures. Next time, I ll learn more on both of these architetures to understand better how to implement it.
### Paul  
I managed the validation of the email and the password. The user can create an account and authenticate via the main activity. I had some problems when testing the CI.
### Scott  
I worked on this course for a little more than 8 hours this week but don't feel like I met my development quota. I probably spent 2-3 of those hours on  logistical work in GitHub. From there, at least another 2 hours were spent reading documentation and designing the `apartment` schema, so the  remaining ~4 hours of actual development feel really inadequate. In future weeks, I'll do more upfront work during the weekend so I can have something to show at our Monday/ Wednesday meetings, which will also allow me to do cleanup work like code reviews/ edits on W & Th instead of doing the bulk of my  development during those times.
## host-me 2
(Louise)