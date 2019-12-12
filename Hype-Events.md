
Hype events are events fired by the [[Hype Runtime]] at various events. In the IDE they can be used in the document panel, on the action panel and as timeline events. This document looks at the usage of these events in the context of JavaScript. The events can be leveraged in the IDE using a [[Hype Function|Hype Functions]]. Each such function has a fixed function signature consisting of the following parameters `hypeDocument`, `element` and `event`.  The Hype Event callbacks use the same function signature as [[Hype Functions]].

HypeDocumentLoad
--
Fires when the document has been loaded
* `element` is the [[Hype Document]] element
* `event.name` is a string containing `HypeDocumentLoad`

HypeScenPrepareForDisplay
--
Fires before the scene is displayed. This callback has limited access to the [[Hype API]] as the [[Hype Scene]] isn't fully loaded yet. This event is great to prepare and change content.
* `element` is the [[Hype Scene]] element
* `event.name` is a string containing `HypeScenPrepareForDisplay`

HypeSceneLoad
--
Fires when a scene is loaded.
* `element` is the [[Hype Scene]] element
* `event.name` is a string containing `HypeSceneLoad`

HypeResourceLoad
--
Fires each time Hype resolves a URL name when preparing resources for display or while preloading resources. 
* `element` is the [[Hype Scene]] element
* `event.name` is a string containing `HypeScenPrepareForDisplay`





HypeLayoutRequest, HypeSceneUnload, HypeSceneLoad, HypeSymbolUnload, HypeSymbolLoad, HypeResourceLoad,, HypeTriggerCustomBehavior, HypeTimelineComplete and the new