# Damian (Scrum Master)
During this sprint, I improved the way multi-day events are displayed. Before, they were only displayed on the first day until midnight. Now, they are displayed over the whole time span. Since I needed to introduce a new data class for the shown events, it took me longer than expected. Nevertheless, the way the two types of events are implemented is a good abstraction of backend (Event) and frontend (ShownEvent).

Additionally, it is now possible to switch between weeks and thus to see events that are set in a week different from the current week. 
This feature itself did not take me that long. The merging of all the branches however introduced some test failures that were quite hard to deal with. 

# Luca
In this sprint, my task was to implement the chat functionality for in-app messanging between users. This feature was one of the most intresting to implement for me so far, as it incorporated many different aspects of android programming, such as on value change listeners for the database and enabling certain actions based on the scroll state of an element (the scroll-to-bottom button). I was able to fully complete my tasks and add the chat feature to our application.

As I wrote the entire chat activity in this sprint, I had to add a lot of code. I also had not had a lot of experience with certain features that I used (such as the listener for the database). I also enjoyed adding new features to the chat such as the sent/read-by-recipient checkmarks which cost some extra time. For those reasons, it took me a little longer to complete the task than anticipated.

Nevertheless, I was able to efficiently complete my task.



# Yann
For this sprint, I've refactored the way our application Dashboard was implemented, making it now built at the root content of each activity. This demanded to change the activities and adapt some UI layouts. Tests have also been changed and added to cope with the new dashboard behavior. Following this, the implementation of the map was also modified, increasing mostly code readability and simplicity. I've also took the opportunity during this task to homogenize parts ouf our tests.

However, my second task didn't quite go as planned. It consisted in fixing a thread bug, which showed up in some tests during the last sprint after having added the google map to our application. I've spent a lot of time trying to figure out work arounds and understand the issue, without any success. As it does not profoundly affect our production application, it has been decided to leave the issue open : see issue #65 together with #80.

I've particularly appreciated how we managed to coordinate the teamwork during this sprint (as some tasks had to refactor the whole code base) especially in planning and sorting in advance the upcoming pull requests and merges into production.

# Lindsay
During this sprint, I started with a big refactoring task, to handle the current user email properly and not have it passed between activities in a not so convenient nor modular way. This task was long and needed to refactor the all code base and almost all tests as well. I was happy to finish it in the allocated time.
Then I implemented a client-side caching module for the database. That went well.
Finally, I added a feature to allow the user to press next after entering informations the app's forms, and have the focus change automatically switch to the next text field. I was able to implement this feature faster than expected, but the testing part was a real struggle at the begining before finding a neat solution, so it ended up great to have some time margin.

Overall this sprint went nicely. 
Many members of the team had to code on most of the codebase for their tasks, but we coordinated well and avoided merging troubles.
I spent a bit more time than expected on code reviews, but this should be part of learning and I will try to be more efficient on this part next sprint.

# Bryan
I did not come across during this sprint. Setting up Google Cloud Console to use Google Places API went pretty smoothly, although it did take me a bit more time than expected since I wanted to set up cost limits on the registered billing account.

Other than that, I must say I probably underestimated the time it took me to do tests in general for all my tasks. Testing composable or activities that come from external library is much harder than I thought. For Google Places Autocomplete activity, I tried using UI Automator without success (it only worked locally, but not in the CI, for some weird reason), and I finally decided to mock the whole location selection process, which required a lot of modularization. For the Map activity, I also struggled to test Google Maps and it was finally decided to not test the markers for now. Experiencing with different testing techniques, frameworks, making sure tests are synchronized with UI loading time, refactoring code, all of this takes a lot of time when testing code that uses external library components. I will try to take this more into account for the next sprints.

# Overall team
Generally, the team made big progress during this sprint. Lots of important features are implemented and work at this point. 

Because only two branches (dashboard and email refactoring) affected most other activities, the process of merging was easier compared to previous sprints. 

Functionalitywise, all of the tasks could be finished successfully and mostly on-time. The caching itself is implemented, but not used for all activities yet. 

The time estimations improved a bit compared to the last sprint. Also, it became easier to have an intuition for separating the more important tasks/parts from the less important ones, which made the development process more efficient.  
Additionally, it helped a lot that we did one PR at a time so that the merging did not introduce unnecessary problems.

Our team also communicated and coordinated well, allowing for smooth and efficient collaboration.