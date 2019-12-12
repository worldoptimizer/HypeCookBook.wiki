## Default values

### Newly added resources are set to auto resize
You can change the default option when new images are inserted to the document by using this command from the Terminal. This is unsupported and may potentially change in a future release.

**Enable**  
`defaults write com.tumult.Hype4 newResourcesAreSetToAutoResize -bool YES`


**Disable**  
`defaults write com.tumult.Hype4 newResourcesAreSetToAutoResize -bool NO`

### Autosave documents
This terminal option sets the auto save feature in Hype. There is also no guarantee that this option will always work with new OS or app updates.

**Enable**  
`defaults write com.tumult.Hype4 ApplePersistence -bool YES`


**Disable**  
`defaults write com.tumult.Hype4 ApplePersistence -bool NO`



