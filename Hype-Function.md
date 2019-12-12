# Introduction

Hype offers a built-in JavaScript [[code editor]] based on [[Tumult HyperEdit]] (currently being revamped as _Blaze_?!) offering limited access to the source of your [[Hype Project]]. The [[code editor]] can be used to edit [[Head HTML]] and the [[Hype Functions|Hype Function]].

Triggering Hype Functions from within Hype IDE
--
Hype Functions can be triggered from four different locations from within the IDE:

### Context
* [[Document Panel]]
   * [[Symbol Panel]]
* [[Action Panel]]
* [[Timeline Action]]

Triggering Hype Functions from JavaScript
--
There are ways to trigger Hype Functions from the document scope. Each Hype Function is registered in the window scope under `window.HYPE_document[DOCUMENTNAME].function()[FUNCTIONNAME]`. DOCUMENTNAME would be your [[Hype Document Name]] and FUNCTIONNAME would be the name of the function you are trying to call.

```javascript
TODO CODE EXAMPLE
```

Hype Function Signature
--

Each function has a fixed function signature consisting of the following parameters `hypeDocument`, `element` and `event`. The parameters `element` and `event` are context dependent, meaning the content changes according to the location the function was trigger from.

**hypeDocument** : 
The content of `hypeDocument` is always the current [[Hype Document API]].

**element** :
The content of `element` is context depended and contains …
* … the [[Hype Scene]] element if triggered on the [[Document Panel]] or as a [[Timeline Action]]
* … the [[Hype Symbol]] element if triggered on the [[Symbol Panel]]
* … the element the action targeted, if triggered on the [[Action Panel]]

**event** : 
Contains in many cases context relevant information but at least always a `name` containing the [[Hype Event]] the Hype Function was called in.