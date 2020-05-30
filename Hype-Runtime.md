The runtime is in the abstraction layer running your the animation you created using the desktop application. Even though Hype creates its output using HTML5 in introduces a set of new abstractions it depends on like Scenes, Layouts, Animations, Shapes that require unique functions to display hence are managed by a JavaScript-powered runtime. The runtime gives Hype the ability to run code across browsers using its abstractions and the runtime works as a layer between what Hype wants to accomplish a what the browser expects. In recent years the browser capabilities are on a trend of unification and empowerment. Trends like Progressive Web Apps, CSS Animations and cutting-edge hardware support are on the rise. Keeping track of the latest developments is certainly a fun endeavor I recommend doing, but in production on just wants to open a familiar setting and start doing the job and the Hype runtime offers this unified experience.


## Bundling and caching
The Hype runtime is bundled into every export. This therefor by default Hype doesn't leverage a central Content Delivery Network. This isn't a bad thing as it makes sure that the exported document JavaScript is delivered with the matching runtime. Hype offers an official CDN since version Hype 4.x and it can be enabled under advanced exports. You can also use your own runtime location there.

## Hype runtime repository
You can find all the latest minified runtimes in 
[this repository](https://github.com/tumult/hype-runtime)
