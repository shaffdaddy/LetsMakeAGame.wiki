# Welcome to the LetsMakeAGame wiki!

Here is where we will keep you up to date with what we are doing and how we are proceeding with the project. This is intended to help anyone who is interested in contributing or learning from this project to be instantly updated with the project itself. Each time we have a session, we will update this page and give you new information as what was discussed and what was decided during our meetings. The meetings occur once a month and our regularly scheduled on Thursdays. Please check out the discord channel and/or slack channel for more information on the meeting times.

# Session 1: Ideation

We started the ideation process with a simple process of word association and then had several points where we voted on what was most liked by the audience. The following is how we organized this process and what resulted.

1. Write down three words that you think would be fun to put in a video game  
   - One word associations, not three word phrases
2. Allowed the audience to pick two words they would like to associate with each other
   - Once two words were associated with each other, then those words could no longer be used
3. Had the audience vote on which two word associations were the most fun to put in a video game
4. Ordered the two word associations based on most votes
5. The two words with the highest amount of votes was considered the most wanted to feature
   - All other two word associations were considered less desirable features, but features that could be put into the game

The end result: Mind Thief was the number one feature we would want to put in to our game

# Session 2: The Pitch

This session was all about, anyone who had an idea about how to implement Mind Thief, pitching it to the group and coming to decision on what game we would like to make the most. The idea here is to get people comfortable pitching their idea to potential investors (in this case the audience). It is great way to flush out your ideas more concretely and convince people to invest their time in putting together the game. Many good ideas were presented and we did not come to a conclusion as to what idea we wanted to go with. There will be a poll being posted in the discord and slack channel in order to allow us to start the next session with a voted on idea.

# Session 3: MVP

We started out with a brief talk about what type of features we wanted to potentially do with our game. We had a pre-existing list we had from the last session and then we voted on which features we would like to do the most. Once the first voting period was over we had a tie between three features that we would want to implement. We then voted again this time limiting the vote to just one of the top three features and we had another tie yet again ;). So we then discussed which feature was more important and/or which feature might be easier to do. This was a practice is attempting to find the feature with the highest business value and the easiest to implement. After the final round of voting we then decided on stealing memories through puzzles as our first feature we want to implement. We then had a discussion on how we might do that and during the next session will break down this single feature and split it into tangle sub sections so we can deliver incrementally.

Here is the feature list: [Feature List](https://docs.google.com/document/d/15H0wKDvMa2c8Ul1zTtOFYfS0X_DMU0d6cyg-qI8vs7o/edit?usp=sharing)

# Session 4: Feature breakdown

During our fourth session we went over the list generated from the previous session and chose to work on a complete user experience for the most wanted feature. That break down was then used to generate a user story and list of tasks that are needed to complete that user story. Those stories are available on the project tab and we will begin to discuss our work flow on each individual task so we can coordinate our work flow so that we can track progress and potentially dive in and start doing some work!

# Session 5: Starting some work!

We started out by discussing the project board and how we wanted to handle the flow of work. We talked about the ideal situations to handle work flow and the limitations within projects at this point in time. The main concern that was pointed out was that since the board doesn't support epics and/or features we need to handle the individual stories/tasks for each card as their own user stories. Whenever a card is moved to the finished column we will then mark the check box for that specific story/task. Once all the story/tasks have all been marked, the card would be considered done. We opened up Unity and started working on the first task in the feature, that story deals with user movement. We did the easiest movement possible and then began writing tests to confirm our behavior. 

# Session 6: Unity learning and work!

We started out discussing the strategies for testing unity game objects. There are several ways to do this but the easiest way to digest it is to think of edit mode tests as your 'unit' tests and play mode test as your integration/system tests. Edit mode has limited use when it comes to Unity and therefore I don't believe spending a ton of time on those tests is value-able. There will be scenarios when you potentially want to test custom editor plugins where that becomes value-able but we discuss that at a later date. For now, we will be focusing our efforts on understanding play mode tests as that test suite will actually run the unity game loop and be more closely related to what an end user would experience. We unfortunately didn't get very far when it comes to the number of tests we wrote. This was in large part due to me forgetting about the limitations of the events you are able to manipulate while running the test runner. Any input/touch events cannot be directly tested within unit, therefore you have to create an abstraction for those particular events. I have a PR (pull request) up for the work that has been done so far but I will review it with everyone at our next meeting

# Session 7: Testing and feature work

In this meeting when went into the weeds on this one a bit. We reviewed how to test Unity components that are notoriously difficult to test. We went into a mini session on how to create mocks and use the appropriately within the tests. We then were able to show that are existing behavior is indeed doing what we would expect it to do. We wrote a few tests and discussed how to pick up speed on the project as this first half of the year has been very slow. I am planning on having a couple of the core features finished by our next meeting and then we can do more of a QnA session and discuss what we would like to do moving forward with this project.

# Session 8: New features and Unity questions

In this meeting we were able to show how to test the remaining player movement requirements. We then started on the memory stealing cases. We showed each other how to use the physics system to detect collisions by using the rigidbody component. After that discussion we implemented some of the memory stealing system. We were able to add a counter to the player, to determine the number of memories collected and display them to the user through the console. After that, we implemented the audio sounds to play when the player steals a memory. We went over how to pull assets from the asset store and started in on the particle system. We experienced some issues when using assets from the asset store for the particle effect due to the universal render pipeline and having older effects on the asset store. This will segue into our next conversation which we will spend some time looking at the particle system and the UI system Unity has. These should be the final two things that we need to get our first epic feature done!

# Session 9: Particles and UI

We started out this meeting discussing particle systems in general. We went over very high level information when it comes to the Unity Particle System. We built a very simple particle system and placed it in our scene so that we could see it in action. There is a lot of material surrounding particles, so I did not go into any painful details around this subject. As we progress further along, I assume we will come back to particles as our game gets more advanced. The second subject we covered was the UI, the UI in Unity is unique in many ways. It behaves in many ways as other GUI systems but there are some major differences. We discussed these differences (mainly no SVG compatability) and how you can mitigate them. The biggest rule that was established is always design for highest resolution and work your way from there. The easiest way to do this, is to take advantage of the anchoring system Unity UI does have. The other good practice is to almost always select scale with screen size for your canvas, this allows your anchoring system to work the same regardless of screen size. We then implemented the score (memory stealing) UI which is just a simple text that gets updated.

# Session 10: Second Feature and more discovery

We starting working on the second feature which is creating the puzzle game. We discussed different ways to implement the puzzle game and how we want to monitor the workflow. We talked briefly about some updated particle effects and we went through the testing system that was used to verify our work. We then started implementing the puzzle game and got to the point where we wanted to monitor user touches. We stopped at this point as time was running short and we will implement those interactions in the following session.

