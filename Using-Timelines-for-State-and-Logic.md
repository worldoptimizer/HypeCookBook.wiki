![TimelineTrain](Using-Timelines-for-State-and-Logic.assets/TimelineTrain.jpg)

First of let us address the elephant in the room. There is a portion of people that really dislike programming or at least the look of code. I even would say that Hype has many users that are using the tool to avoid dealing with code and would like to do everything visually. Hype is built on a runtime and abstracts away much of the need to learn code or offers the [[Action Stack]] to use the parts of the runtime through stackable form inputs. Eventually learning code is the best way of using logic in Hype and JavaScript is actually pretty beginner-friendly. That said, there are times only simple logic is needed and before going full on JavaScript the animation engine in Hype actually offers ways to mange these use cases …



## Using the timelines for function state, progress and process management. 

<img src="Using-Timelines-for-State-and-Logic.assets/TimelineKeyframeExample1.png" align="right" width="400">The timeline itself contains already an essential state component: the play head or time progression. In plain English, the time code the timeline is currently at while being played back. Combine this with [[Timeline Actions]] and additional timelines and you're able to mange a simple application state without coding. Let us think about a timline as a rail we are driving our train down using the Action Stack to trigger other action in our document once we reach them. Imagine this simple setup to start and stop a timeline when pressing a button.

1. Create in an *timeline* called `toggle play`

2. The first [[Timeline Action]] *key frame* on `toggle play` stops the `Main timeline` and stops itself 
3. The second [[Timeline Action]] *key frame* on `toggle play` continues the `Main timeline` and also allows it to restart and pauses `toggle play`
4. Create a *button* on stage (or any other place that allows the Action Stack) that triggers "Continues  Timeline" on the  `toggle play` timeline and can also restart it

This simple setup will do the following:

* **The first click** on the *button* continues the timeline `toggle play` and then the [[Timeline Action]] **pauses** the `Main timeline` and `toggle play`
* **The second click** on the button again continues the timeline `toggle play` and then the [[Timeline Action]] **continues** `Main timeline` and pauses`toggle play` again
* … starts over

This leads to a state change of the `Main timeline` alternating from **pauses** to **continues** and loops through these two states every time you click the button.

The option *can restart timeline* is also essential on the button triggering Continue Timeline and the Timeline Action continuing the `Main timeline` for this logic to work endlessly, as the default behavior in Hype when using Continue Timeline stops at the end of an timeline and doesn't restart it.

I hope this illustrates how easy it is to create a simple state using the time progression in an additional timeline to drive and mange a state.



## Using conditional logic with go to time in timeline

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