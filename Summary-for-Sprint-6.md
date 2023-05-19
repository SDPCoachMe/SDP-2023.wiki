# Damian
During this sprint, I added the feature that a coach can choose between private and group event when creating an event. 
Once an event is saved, the user gets back to the schedule and sees the updated schedule, group events included.

In the beginning of this sprint, I had to write the database functions needed by the team. However, as we all started our tasks at different times in the sprint, it was hard to implement everything as needed by the other team members. Next time I have such a task, I should plan things with the affected team members in a meeting, drawing all the flows a user/coach goes through. 

After merging my PR of the main group event feature, I found a bug. As I knew that Bryan started to refactor quite some functions that concerned the bug, I and Luca helped him at the merge. We finally got the Bryan's branch working, the bug being fixed.
This this was by far the most stressful sprint of the whole project.

# Luca
In this sprint, my task was to implement the group chats for group events. This task was very interesting as it required refactoring both the ChatActivity and the cloud functions to accomodate the new features. I also adapted the way contacts are displayed when viewing the messaging section. Now, the user can also see the last message sent in the chat like in most messaging apps. Preventing the cache from showing stale data was quite a task but I was able to accomplish that after a little while.

This task took a little longer to accomplish than anticipated as there was a large merge that needed to be done coming from the pull request enabling the offline mode which meant that quite a few tests had to be adapted to work with the new app implementation. Also, in this destabilization sprint many tasks depended on each other which made coordinating them more difficult than otherwise. I also helped Damian with a bug fix and Bryan with the merge following that bug fix. Therefore, it took me a little longer to accomplish my task and I spent a little more time working than anticipated. Nevertheless, I was able to fully complete my task for this sprint.

# Yann

During this sprint, I've implemented the weather forecast pipeline. I've took some time to decide which design to follow and ended up chosing an MPV-like structure. This simplified the testing part and splitting a weather forecast retrieval into seperate subtasks. A weather cache was also added to the CachingStore making the weather forecast robust against offline mode.

I've also helped Lindsay on the data-coherence-persistence branch to fix bugs, mainly those related to the merge with the new location pipeline.

I've finally found a work around for our 'Not on main thread' issue thanks to a new comment on the public github issue. This enabled to uncomment the tests that were failing because of this bug.

# Lindsay (Scrum Master)

During this sprint I had to finish the offline-mode related tasks. These tasks required the refactoring of the whole codebase, including all activities and tests. Races appeared in many previously written tests that were not robust enough for more asynchronous actions happening in parallel, but I used the opportunity to refactor them so any further modification will be easier.

It was challenging as many tasks depended on the merge of my code, so I tried to be as quick as possible to try and avoid blocking my teammates for too long.
I was able to finish both of my tasks and have the functionality working nicely, with offline mode, data persistence even when fully closing the app and stale-data avoidance.

# Bryan

During this sprint, my task depended on a lot of others' work. To finish wiring up the GroupEventsListActivity and GroupEventDetailsActivity, I needed the database and local data persistence refactoring to be completed, and I also needed access to the database methods that allow to join a group event and fetch group events from the database. Given all those dependencies, I could only start writing tests and wiring up the data flows and intents in my activities in the last few days of the sprint. This generated quite a bit of stress, and I was finally able to merge only on Thursday night. Other than that, I encountered no particular issues in the completion of my tasks. The major issue was the interdependance of my tasks with others' which delayed a lot my workflow. This could not really be avoided, given the destabilization sprint goal was to implement one big feature, as opposed to small different unrelated features.

# Overall Team

This destabilisation sprint was challenging but very interesting for the team.

We managed to get all the functionality for group events working.

The most difficult part was that there was lots of interdependence between tasks. The team communicated very well which allowed to have fast progress during the sprint and get all the tasks done. 
In order to improve for next sprint, it is important to analyse clearly the dependences between tasks at the beginning to have the base features ready as soon as possible to get going with the rest of the tasks.

The team is pleased with the outcome of this challenging sprint and the functionality of the app.