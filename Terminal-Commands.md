# Default values

Newly added resources are set to auto resize
---

You can change the default option when new images are inserted to the document by using this command from the Terminal. This is unsupported and may potentially change in a future release.

**Enable**  
`defaults write com.tumult.Hype4 newResourcesAreSetToAutoResize -bool YES`

**Disable**  
`defaults write com.tumult.Hype4 newResourcesAreSetToAutoResize -bool NO`

<sup>source: https://forums.tumult.com/t/png-files-fail-to-show-in-preview-safari/15708/5</sup>

Autosave (Apple persistent) documents
---

This terminal option sets the auto save feature in Hype. There is also no guarantee that this option will always work with new OS or app updates.

**Enable**  
`defaults write com.tumult.Hype4 ApplePersistence -bool YES`

**Disable**  
`defaults write com.tumult.Hype4 ApplePersistence -bool NO`

<sup>source: https://forums.tumult.com/t/disable-auto-save/15783/2</sup>

Set GIF-Rendering engine
---

That said, in Hype 3.5 and prior, Hype used Apple’s GIF export instead of ImageMagick’s. Overall we found the ImageMagick engine typically produces better results and lower sizes, but this is content dependent and not always the case. If you want to see what Apple’s engine can provide, there is a hidden preference that can be activated in the terminal.

**Let Apple create the GIF**  
`defaults write com.tumult.Hype4 AnimatedGIFEngine Apple`

**Use ImageMagick built into Hype**  
`defaults write com.tumult.Hype4 AnimatedGIFEngine`

<sup>source: https://forums.tumult.com/t/problems-with-the-quality-of-gifs/16996/11</sup>




