# Damian
During this sprint, I converted the google maps bootcamp to kotlin. I figured out that it might get hard to get a decent amount of coverage for the map features. 

Furthermore, I implemented the front-end of the activity where a user can view and modify the personal profile data. It is implemented in a way that one can easily extend it, in case a user should have more personal data in the database.

Since this was the first activity I got to test in kotlin with jetpack compose, it took me longer than I thought. Consequently, I did not have time to start the schedule activity during this sprint.

# Luca
My task during this sprint was to convert the Google Authentication bootcamp to kotlin. I had a hard time testing the sign in related code, as I could not figure out how to mock the firebase google authentication. <br>
To write the actual Google Authentication part for our application, I didn't have many difficulties. The only problem I encountered was that I forgot that every computer simulating our application needed to have their SHA-1 key in our Firebase project. Only once we added those, the otehr team members were able to login successfully.<br>

For the last part, I wrote the backend for the EditProfileActivity. Here I finished coding more quickly than expected but then spent more time on the testing than anticipated and, therefore, did not have enough time to write all the tests I would have liked to.<br>
In the next sprints, I will make sure to plan more time for testing.


# Yann
My task was to create the Dashboard activity. As I got familiar with Compose, I thought the task would actually take less time than estimated as it only consisted in writing UI code, but in the end I underestimated the time for testing/building and making the code ready for the main branch. Also I spent too much time trying to figure out how to directly test mutable states in Compose, which ended up in simple UI tests as advised by the team.

I will try to not fall into too ambitious tasks for next sprints, as getting maintainable, tested and CI-accepted code takes alone a lot of time.

# Lindsay
Overall this sprint went well as I was able to finish both of my tasks. The first task, was more about UI and went fine, getting used to Jetpack Compose at the same time. This task needed access to the database to store data, so I had to overlap the coding with that of the second task. The second task was about structuring the database and make it accessible easily, and it took some time to think ahead and get the structure right for the app. It was great to get the whole team to approve the database structure and the implementation went smoothly.

I had a hard time for dependency injection and it was harder than I thought to get a clean way for the tests to automatically use a Mock database instead of firebase. Some build issues were had as well as some issues with method on futures not being in the used java version for the app but clean solutions were found. 
I will try to pull changes from main branch into dev branch more often the next sprint to allow easier merges.

# Bryan (Scrum Master)

This sprint went pretty well, although the end was a bit stressful. As I was assigned the task to link all the activities together, I needed to wait for everyone to finish their tasks before I could start mine, which meant I had to start my task the day before the end of the sprint. I also found an issue in the database code which lead to a bug in my code, but was hard to discover. Being the Scrum Master, I also had to do the demo, which I could only start coding and testing a few hours before midnight. I think that for the comfort of the Scrum Master, it might be a good idea to follow a strict rule of "PRs should be merged before the last Thursday of the sprint". Also, I've had to add a lot of TODOs in the code for things that were left unfinished, and it might be good to allocate some time in the sprint to fix such issues and do code refactoring, to make sur we keep a clean codebase that is easy to read and navigate through.

# Overall team

We quickly developed a great team work, especially with the weekly meetings ! :) We should have avoided assigning one team member to the whole activities linking part because that member then had to wait for everyone to finish their part. More generally, it seems easier to assign the front end and back end of an activity to the same developper, to avoid one having to wait for the other. This was an issue for a lot of developpers during this sprint since most had to wait for the database methods to be finished for example.

Overall, our time estimations were too low so, in the future, we will plan more time for our tasks, especially if they differ from tasks we have completed already as with unknown tasks, reading the docs online takes quite some time.

As stated in Bryan's summary, it seems appropriate to follow a rule of "PRs should be merged before the last Thursday of the sprint". Taking care of code refactoring / keeping the code clean and removing TODOs is also an issue that needs to be addressed.