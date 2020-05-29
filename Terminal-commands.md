# Boolean settings


Newly added resources auto resize
---

You can change the default option when new images are inserted to the document by using this command from the Terminal. This is unsupported and may potentially change in a future release.

**Enable**  
`defaults write com.tumult.Hype4 newResourcesAreSetToAutoResize -bool YES`

**Disable**  
`defaults write com.tumult.Hype4 newResourcesAreSetToAutoResize -bool NO`

<sup>source: https://forums.tumult.com/t/png-files-fail-to-show-in-preview-safari/15708/5</sup>

Use color picker pop over
---

You can change the default behavior of the color picker to float or be a popover (being the default).

**Enable**  
`defaults write com.tumult.Hype4 useColorPickerPopOver -bool YES`

**Disable**  
`defaults write com.tumult.Hype4 useColorPickerPopOver -bool NO`

<sup>source: https://forums.tumult.com/t/floating-color-picker/18625/2</sup>

Autosave documents (Apple persistence) 
---

This terminal option sets the auto save feature in Hype. There is also no guarantee that this option will always work with new OS or app updates.

**Enable**  
`defaults write com.tumult.Hype4 ApplePersistence -bool YES`

**Disable**  
`defaults write com.tumult.Hype4 ApplePersistence -bool NO`

<sup>source: https://forums.tumult.com/t/disable-auto-save/15783/2</sup>


Show all browsers and not only Tumult approved ones
---

This terminal option disables the Tumult whitelist for allowed preview browsers.

**Enable**  
`defaults write com.tumult.Beta.Hype4 showOnlyApprovedPreviewBrowsers -bool YES`

**Disable**  
`defaults write com.tumult.Beta.Hype4 showOnlyApprovedPreviewBrowsers -bool NO`

<sup>https://forums.tumult.com/t/no-love-for-brave/15578/2?u=maxzieb</sup>

Use the full versions of the Hype Runtime (non-minified)
---

This terminal option enables the use of unminified versions of the [[Hype Runtime]]. Note that this option creates an error (404) when using the official Hype Runtime CDN as that doesn't include full runtime versions.

**Enable**  
`defaults write com.tumult.Hype4 UseFullHypeJSTemplate -bool YES`

**Disable**  
`defaults write com.tumult.Hype4 UseFullHypeJSTemplate -bool NO`

<sup>https://forums.tumult.com/t/i-need-the-non-minified-version-of-the-code/14222/6?u=maxzieb</sup>


# Other settings

GIF-Rendering engine
---

In Hype 3.5 and prior, Hype used Apple’s GIF export instead of ImageMagick’s. Overall the ImageMagick engine typically produces better results and lower sizes, but this is content dependent and not always the case. If you want to see what Apple’s engine can provide, there is a hidden preference that can be activated in the terminal.

**Let Apple create the GIF**  
`defaults write com.tumult.Hype4 AnimatedGIFEngine Apple`

**Use ImageMagick built into Hype**  
`defaults write com.tumult.Hype4 AnimatedGIFEngine`

<sup>source: https://forums.tumult.com/t/problems-with-the-quality-of-gifs/16996/11</sup>


Seeing arguments and capturing output from [[Exportscripts]]
--

In the course of developing an Export Script, you may be curious to get better visibility into what is being passed to your Script, and the output that Hype sees. You can enable Hype to log via enabling this default:

**Enable**  
`defaults write com.tumult.Hype4 enableExportScriptDebugLogging -bool YES`

**Disable**  
`defaults write com.tumult.Hype4 enableExportScriptDebugLogging -bool NO`

Or, if you are using a beta version of Hype, you must use this command:

**Enable**  
`defaults write com.tumult.Beta.Hype4 enableExportScriptDebugLogging -bool YES`

**Disable**  
`defaults write com.tumult.Beta.Hype4 enableExportScriptDebugLogging -bool NO`

You can then view the output by running this command in the Terminal (Sierra):

`log stream --style syslog --predicate '(processImagePath contains[c] "hype") && (category != "security_exception")'`

<sup>source: https://github.com/tumult/hype-export-scripts</sup>

## The following features are without source and taken from Hype source

Opens a color editor to change the appearance of Hype
---

This tool was probably used to create the darkmode. You can load and save color settings with it. Use at own risk.

**Enable**  
`defaults write com.tumult.Hype4 ShowColorEditorOnLaunch -bool YES`

**Disable**  
`defaults write com.tumult.Hype4 ShowColorEditorOnLaunch -bool NO`


Show license processor, document number and build number
---

This shows some additional information about the app and the document. Some can be anyway found under "about" but maybe still useful to somebody. Use at own risk.

**Enable**  
`defaults write com.tumult.Hype4 ShowTitlebarBuildInformationButton -bool YES`

**Disable**
`defaults write com.tumult.Hype4 ShowTitlebarBuildInformationButton -bool NO`