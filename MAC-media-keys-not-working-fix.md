Out of sudden my mac media keys weren't working as expected. There could be two reasons, 

* Chrome has set keyboard shortcuts  
      chrome://extensions -> scroll down to keyboard shortcuts and disable.
* Function keys unloaded from Launch Agent. Enable by  
`launchctl unload -w /System/Library/LaunchAgents/com.apple.rcd.plist`  
`launchctl load -w /System/Library/LaunchAgents/com.apple.rcd.plist`
