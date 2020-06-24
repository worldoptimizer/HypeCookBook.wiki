![TimelineTrain](Using-Timelines-for-State-and-Logic.assets/TimelineTrain.jpg)

First of let us adress the elphant in the room. There is an portion of people that really dislike programming or at least the look of code. I even would say that Hype has many users that are using the tool to avoid dealing with code and would like to do everything visually. Hype is built on a runtime and abstracts away much of the need to learn code or offers the [[Action Stack]] to use the runtime easily. In the long run learning code is the best way of using logic and JavaScript is pretty beginner friendly. That said, there are times only a simlpe logic needs to be employed and before going full on JavaScript the animation engine in Hype actually offers ways to mange these usecases …



## Using the timelines for function state, progress and process managment. 

The timeline itself contains already an essential state component: the playhead or time progression. In plain english, the timecode the timeline is currently at while being played back. Combine this with [[Timeline Actions]] and additional timelines and you're able to mange an simple application state without coding. Let us think about a timline as a rail we are driving our train down using the Action Stack to trigger other action in our document once we reach them. Imagine this simple setup to start and stop a timeline when pressing a button.

1. Create in an additional timeline called `toggle play`

2. The first [[Timeline Action]] keyframe on `toggle play` stops the `Main timeline` and stops itself 
3. The second [[Timeline Action]] keyframe on `toggle play` starts the `Main timeline` and stops itself 
4. Create a button that continues the timeline on `toggle play` and can also restart

I hope this illustrates how easy it is to create a simple state using the time progression in an additional timeline to drive and mange a state.



## Using conditional logic with goto time in timeline

Draft

* Using timeline jumps for conditional logic

## Using more advanced logic with trigger custom behavior

If you add some JavaScript or a minimal extension like Hype Command Pipeline you can even achieve advanced logic …

Draft

* Using regular custom behavior for state switching
* Using Hype Command Pipeline for more advanced logic switching



## Switching to JavaScript

Draft

* simple example in JavaScript
* Using hypeDocument.customData for State in JavaScript 