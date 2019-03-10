Welcome to the timecamp-cli wiki!

# Apple Scripts Examples

```
set theResponse to display dialog "What are you working on?" default answer "" with icon note buttons {"Find matching task"}

set msg to do shell script "export PATH=\"/usr/local/bin:$PATH\"
	timecamp -t start-timer -a -n \"" & (text returned of theResponse) & "\""

display dialog msg buttons {"Ok"}
```

```
tell application "OmniFocus"
	tell front document
		tell content of document window 1
			try
				set theSelectedItem to value of first selected tree
			on error errText
				error "No item selected."
			end try
			set itemTitle to name of theSelectedItem
			set ofID to "of_" & id of theSelectedItem
			set ofPID to id of containing project of theSelectedItem
			set ofName to name of containing project of theSelectedItem
			
			set msg to do shell script "export PATH=\"/usr/local/bin:$PATH\"
				timecamp -t start-timer -a -n \"" & itemTitle & " -- " & ofName & "\""
			
			display dialog msg buttons {"Ok"}
			
		end tell
	end tell
end tell
```

```
set msg to do shell script "export PATH=\"/usr/local/bin:$PATH\"
				 timecamp -t stop-timer"

display notification msg with title "TimeCamp Timer"
```