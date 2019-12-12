
Hype events are events fired by the [[Hype Runtime]] at various events. In the IDE they can be used in the document panel, on the action panel and as timeline events. This document looks at the usage of these events in the context of JavaScript. The events can be leveraged in the IDE using a [[Hype Function|Hype Functions]]. Each such function has a fixed function signature consisting of the following parameters `hypeDocument`, `element` and `event`.  The Hype Event callbacks use the same function signature as [[Hype Functions]].

HypeDocumentLoad
--
Fires when the document has been loaded
* `element` is the [[Hype Document]] element
* `event.type` is a string containing `HypeDocumentLoad`

HypeScenPrepareForDisplay
--
Fires before the scene is displayed. This callback has limited access to the [[Hype API]] as the [[Hype Scene]] isn't fully loaded yet. This event is great to prepare and change content.
* `element` is the [[Hype Scene]] element
* `event.type` is a string containing `HypeScenPrepareForDisplay`

HypeSceneLoad
--
Fires when a scene is loaded.
* `element` is the [[Hype Scene]] element
* `event.type` is a string containing `HypeSceneLoad`

Return options
* `return` the value `false` switch scenes **without** firing scene load actions defined in the IDE and [[Timeline Actions]] at time index 00:00,00
* Don't return anything to leave as is (in case your only observing)

HypeResourceLoad
--
Fires each time Hype resolves a URL name when preparing resources for display or while preloading resources. 
* `element` is the `undefined`
* `event.type` is a string containing `HypeResourceLoad`
* `event.url` is a string containing the URL to the file

Return options
* `return` a string containing a different or modified resource URL
* `return` a string containing the resource as Base64-encoding (works only on images/SVG)
* Don't return anything to leave as is (in case your only observing)





HypeLayoutRequest, HypeSceneUnload, HypeSceneLoad, HypeSymbolUnload, HypeSymbolLoad, HypeResourceLoad,, HypeTriggerCustomBehavior, HypeTimelineComplete and the new

Register Hype Eventlistener
--
You can register Hype Event listener using the following code in a script tag in [[Head HTML]]. You can also use the Hype Eventlistener in an external library you link to your page.

```javascript
function HypeDocumentLoadCallback(hypeDocument, element, event) {
	//your code goes here
}

if("HYPE_eventListeners" in window === false) { window.HYPE_eventListeners = Array(); }
window.HYPE_eventListeners.push({"type":"HypeDocumentLoad", "callback":HypeDocumentLoadCallback});
```

Creating custom event and triggering Hype Events manually
--
The regular [[Hype API]] doesn't offer a way to trigger events. But the following functionality found in the  [[Hype Runtime]] and tweaked to work as an extension allows triggering Hype Events manually. If you register this as a [[Hype Extension]] you can trigger, forward and create Hype Events. 

```javascript
/**
* hypeDocument.notifyEvent
* @param {object} containing at least type as name of event
* @param {HTMLDivElement} element
*/
hypeDocument.notifyEvent = function(event, element) {
    var eventListeners = window['HYPE_eventListeners'];
    if (eventListeners == null) {
        return;
    }
    var result;
    for (var i = 0; i < eventListeners.length; i++) {
        if (eventListeners[i]['type'] == event['type'] && eventListeners[i]['callback'] != null) {
            result = eventListeners[i]['callback'](this, element, event);
            if (result === false) {
                return false;
            }
        }
    }
    return result;
};
```