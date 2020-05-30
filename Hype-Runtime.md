The runtime is the abstraction layer enabling the projects you create in the Hype desktop application to run across different browsers. Even though Hype renders its output using HTML5, it introduces a set of new concepts like Scenes, Layouts, Animations and Shapes in the application. These concepts require unique functions to be rendered, hence they need to be managed by a JavaScript-powered runtime. The runtime works as a layer between what the Hype project file wants to accomplish and what the user's browser capability offers, smoothing out vendor specific quirks. In recent years the browser capabilities are on a trend of unification and empowerment. Trends like Progressive Web Apps, CSS Animations and cutting-edge hardware support are on the rise. Keeping track of the latest developments is certainly a fun endeavor I recommend doing, but in production one just wants to open a familiar setting and start doing the job. The Hype runtime, even though sometimes limited, offers exactly this unified experience.


## Bundling and caching
The Hype runtime is bundled into every export. Therefor, by default Hype doesn't leverage a central Content Delivery Network. This isn't a bad thing as it makes sure that the exported document JavaScript is delivered with the matching runtime. That said, Hype offers an official CDN since version Hype 4.x and this feature can be enabled under advanced exports. You can also setup and use your own runtime repository.

## Hype runtime repository files
You can find all the latest minified runtimes in 
[this repository](https://github.com/tumult/hype-runtime)
