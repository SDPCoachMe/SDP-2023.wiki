# Damian
During this sprint, I was working on a first version of the schedule to display the events/meetings a user has planned. I found a good tutorial on how to create such a schedule which gave me the code skeleton to start off relatively quickly. The big part of the time I spent on the backend part however. Storing a list of objects (in this case Events) in the database was a new challenge. 

In the end, as Lindsay refactored the function getUser of the database I had to change quite some code, but now it is way cleaner than without Lindsay's changes. Those changes are also the reason why my tasks used up significantly more time than planned and expected. But since it was needed to complete both tasks completely to be able to even write any tests, I invested a bit more time in this sprint than previewed. Now that the basic schedule functionality is there, for the next sprint it should be better feasible to meet the time expectations.


# Luca (Scrum Master)
This week, my tasks did not create any particular problems. I did not perfectly estimate the time for all my tasks but in the end, the average was a good fit in total. As I was the Scrum Master this sprint and had to plan the demo, I took over one task of a team member (allowing the editing of a user's favorite sports from the ProfileActivity) so that we would have a functional Application concerning the selected sports entries in the database. Otherwise the sports would have been deleted after editing the profile. This feature lead to me taking up a more time than intended for coding.

Additionally, I found and fixed a bug causing tests to fail sometimes and in one of my code reviews, I found two errors which lead to the code review taking longer than expected, as I also detailed how to fix the issues in my review text. Since I had an idea of how to fix the errors, I thought it would be most efficient to find a solution for them myself.

As already mentioned in the last sprint by Bryan, aiming for the last merges to the main branch to be completed by Wednesday evening takes a lot of pressure off the Scrum Master and the team as it allows for more time to prepare the demo and for potential problems to be fixed in time.

# Yann
For this sprint, I completed the task on showing the user location on the map, which took more time than estimated. Adding the map to the application did not raise any issues, but I underestimated the time needed to retrieve the user location data. I could update and add some UI tests but as in the bootcamp map of Damian, the google api makes the testing hard, especially when we use recently created Compose objects as in this project. 

I had also issues with handling device permissions for location and merging into the main. I had to resolve conflicts issued by the map when merging the other tasks of the team.

I've also spent some time fixing a bug on a Intents race condition in tests, fix that I just integrated into my map-related task branch.

I could not complete my second task as it needed the location of nearby coaches which could not be implemented this sprint (related to the Places API issue in Bryan's summary). We spent some time discussing about this with the team, more precisely on how to store the locations in the database. But in the end, I believe my second task would take less time as estimated as soon as the locations are available. I'm glad that I managed to make the user location retrieval work and provide the wanted map functionality in this sprint and I've really appreciated our teamwork this week.


# Lindsay

This sprint went pretty well on my side. 
I had to spend a little more time than expected on finishing the UI for the selection of favorite sports at signup on a specific activity, and having a complete test suite. I will be careful on planning enough time for UI tasks on next sprints.
Backend coding and refactoring of the database related code was quite some work but the time estimation was accurate.
We had to adapt a little more to each other's new code during this sprint but I think we handled it well and did not loose much time.

I also spent some time on setting up a firebase emulator to test the database code locally and it was working.
If we need more coverage in the future, we will be able to have it in CI as well.

# Bryan
The major issues I encountered this sprint were all more or less linked to the same factor: my time estimation for the tasks were too low. First of all, while refactoring the test tags, I didn’t take into account the time I would spend looking up online for the best way to make it modular (design phase). Also, when I implemented the location selection in the sign up activity, I chose to use Google’s Places API and I lost a big amount of time reading its documentation.

For future sprint, I will thus try to take more into account the design/documentation phase in the time estimates of my tasks.

Another few points:
- I decided to take some time to install the version of Jacoco compatible with Jetpack Compose, and this turned out to take way more time than expected, given that I did not know much about maven and gradle. Here too, I had to read a lot of documentation, and more help from the SDP staff would have been really appreciated. Although I learned a lot in the process, I also lost a lot of time for this sprint.
- I discovered very late in the process that Google Places API cannot be set up without adding billing details. This meant that about 4 hours worth of coding could not be merged into main given that we need to discuss with the coaches whether we want to/can enable billing or not. This touches both my tasks related to setting up location in the user profiles.

From now on, I will try to spend less time on tasks which are not in the sprint backlog. I will also expect that APIs might not always be free and inform myself about this before starting to code.

# Overall team
In this sprint, having dependencies between different coders created some issues, but they were better handled than last sprint. As we were able to split the tasks into more small ones than previously, most of the dependencies were between smaller tasks. This meant that for most dependencies, the coder who had to wait for another tasks completion to integrate their feature, the wait time could be reduced to a minimum.

Additionally, the overall efficiency of working together and on one's own tasks, increased compared to the last sprint, as our team got better at android coding and the general Scrum development process.

However, also in this sprint, our time estimations were on the lower end. This lead to us not being able to complete all tasks intended for this sprint. Nevertheless, our team made a lot of progress in this sprint and we will be able to complete those tasks in the next sprint.
