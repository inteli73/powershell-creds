# Powershell Credential Stealer
A Powershell script I made that gets browser and wifi passwords and usernames within mere seconds.

## Setup

Replace the
```DISCORD_WEB_HOOK_HERE```
with your own Discord Webhook

## How It Works

Enters the root of the targets ```C:\```

Removes the ```/temp``` folder if already there.

Creates the ```/temp``` folder and CD's into it.
Invokes a web request to my Github repo,
### https://github.com/inteli73/w/raw/refs/heads/main/WebBrowserPassView.exe
### (Check out that Github repo for more info)

Downloads it as ```w.exe```

Runs it with ```./w.exe /stext pass.txt```

Waits 3 seconds and uses ```curl.exe``` to send to your Discord Webhook.

Uses ```netsh wlan``` show profiles blah blah blah for network creds.

Then uses your Discord Webhook again.

CD's out of ```/temp``` and deletes it.
Removes the run menu history and exits.
All in a matter of seconds :3


# ISSUES
```https://github.com/inteli73/powershell-creds/blob/main/powershell_script_defender_bypass.txt``` Does not work! Open ```Windows Security``` >>> ```Virus & threat protection``` >>> ```Virus & threat protection settings``` >>> And turn off ```Real-time protection``` For it to actually run!
if you want to a kind of web shortcut i recommend using an unlisted Pastebin file.

# PURPOSES
This is only educational and informational purposes!
I am not responsible for any harm that this script causes!
