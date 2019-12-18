querySelector 
--

In most cases a `querySelector` is better than using `getElementById`. By nature Hype has multiple scenes and specially symbols and this mostly doesn't work for keeping ID's unique. Hype offers some workarounds that resulted in the function `hypeDocument.getElementbyId` abstracting the regular `document.getElementById` (using a lookup and scene scope) but I generally would advise to use `querySelector`. Read the following introduction:

https://www.w3schools.com/jsref/met_document_queryselector.asp

Scoping the search to your current scene
--
`document.querySelector` is searching from a document level but can also be used from each HTMLNode element, so I always get the node element of my current Hype document to scope `querySelector` search to only the current document or even better the current scene. In a Hype function this looks like this (given the latest release of Hype):


![image|689x320](https://hypecookbook.de/media/uploads/L7kAPoaSKBrv.png)   
```javascript
// Example search assuming element to be a valid scene container:
var searchResultElm = element.querySelector('.whatEver');

// Example search while fetching a scene container first
var hypeSceneElm = document.getElementById(hypeDocument.currentSceneId());
var searchResultElm = hypeSceneElm.querySelector('.whatEver');
```

---

Scoping the search to your current document
--
In some cases you want to scope to the Hype Document (containing all scenes). In most cases it is recommended limiting the scoping to the scene, though (see above):

```javascript
// Example search while fetching a document container first
var hypeDocElm = document.getElementById(hypeDocument.documentId());
var searchResultElm = hypeDocElm.querySelector('.whatEver');
```

---

querySelectorAll
--
As `querySelector` always returns a single (first) found element (or null) there is a second command for finding multiple element called `querySelectorAll`. It returns a list of (HTML)Nodes rather than a single element. You can easily loop over them once you have them… I won't repeat the explanation of scoping as this is covered in the above example. This example focuses on the loop over a list of found elements. But first read about `querySelectorAll`:

https://www.w3schools.com/jsref/met_document_queryselectorall.asp

![image|690x370](https://hypecookbook.de/media/uploads/owk7g0iX_TdW.png) 

```javascript
var hypeSceneElm = document.getElementById(hypeDocument.currentSceneId());
var searchResultElm = hypeSceneElm.querySelectorAll('.whatEver');

// modern forEach loop
searchResultElm.forEach(function(currentElm, index){

	/* Use the following vars in here:
		currentElm is the current element in the loop
		index is the current index number in the loop
	
	PS: vars can be renamed to your desire, though
	*/
	
});
```