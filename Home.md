**IMPORTANT NOTICE:**  The current stable version (6/1 update) will be the final for this build.  I'm re-writing the entire application to be more extensible.  The future build will allow:
- Custom external UIs via service hosting.  Don't like mine? Make your own!
- Ability to easily create wrapper DLLs for other IRC clients.  Don't use mIRC?  Not a problem!
- More flexibility to extend AutoDL.dll without versioning issues.  Don't feel like updating your UI or wrapper for new features?  Don't have to!

Due to this rewrite, the WiX# installer has been postponed until the new version.

---

Welcome to the mIRC AutoDL program wiki!  This program is confirmed working with mIRC v7.32 and I've seen no documented scripting engine changes to indicate it will not work with up to mIRC v7.43.  Enjoy!
	
[Latest Version - 6/1 Update](https://github.com/Rinsho/mIRCAutoDL/releases)  
**Requirements:** mIRC v7.32 or later, .NET Framework 4.5

[I. Introduction](https://github.com/Rinsho/mIRCAutoDL/wiki#introduction)  
[II. Setup](https://github.com/Rinsho/mIRCAutoDL/wiki#setup)  
[III. Usage](https://github.com/Rinsho/mIRCAutoDL/wiki#usage)  
[IV. Known Issues](https://github.com/Rinsho/mIRCAutoDL/wiki#known-issues)  
[V. Future Development](https://github.com/Rinsho/mIRCAutoDL/wiki#future-development)  
[VI. Updates](https://github.com/Rinsho/mIRCAutoDL/wiki#updates)  

---

###**Introduction**
AutoDL is a project I conceived to deal with some limitations of the XDCC protocol for the downloader (not the bot/server).  
- You can only request one file at a time.  Many XDCC bots have introduced small queues to help with this issue, but this leads to the following problems.  
- If you wish to download multiple files, you must either A) manually accept each download, or B) open up your trusted list for however long you are AFK, even if the downloads have completed.  
- If utilizing a queue, changing what is queued (removing, for instance) requires dumping what you have queued and re-queueing.  It is not a fluid process if multiple files are queued.  
- If you need to interrupt your downloads or quit IRC there is no way to save what you have previously queued.  You have to write down or remember names and packet numbers for the next time you download.  
- Many casual users of IRC don't remember the syntax for the XDCC protocol.  

My program handles all these issues and adds some quality-of-life options for the user.

###**Setup**  
Setup is very simple.  Copy the DLLs into your `mirc.exe` directory (example - `C:\Program Files (x86)\mIRC`) and the INI into your scripts directory (example - `C:\Users\<UserName>\AppData\Roaming\mIRC\scripts`).  Alternatively, you can open the script editor in mIRC and simply copy/paste into the default `remote.ini` instead of overwriting it.

In mIRC, follow these steps:  
1. Go to `Options`  
2. Select `DCC`  
3. Select `Auto-get file` in the `On Send request` section on the right  
4. Set `If file exists:` to either `Overwrite` or `Resume`, see note below.  
4. Click the `Trusted` button  
5. Check both `Limit auto-get to trusted users` and `Show get dialog for non-trusted users`  

This will allow you to AFK and let my program handle the trusted users list as it goes through the downloads only allowing auto-get for a specific download while that download is running.

*Note:*  When `Retry Failed Download` option is turned on in the `AutoDL` program, `Cancel` will cause an infinite cancel/restart loop.  `Ask` will require you to tell `mIRC` what you wish to do manually.  `Overwrite` will automatically overwrite the failed file.  `Resume` will attempt to resume downloading where the file failed.

###**Usage**
**Downloading:**
- *Add:* Simply add any XDCC bot's name, add the desired packet numbers, and click `Add`.  The download will start automatically.  Packets can be just numbers, or if you wish to include a range, you can do so like this: `15-30`.  Packets should be separated by a comma, a space, or a combination of both.  
- *Remove:* To remove a download, click the download in the window, then click the `Cancel Selected` button.  
- *Clear:* Click `Clear Queue`, which will cancel all queued downloads, and clear the main window.  
- *Pause:* To paused queued downloads for later, click `Pause Queue`.  
- *Resume:* To resume a paused queue, click `Resume Queue`.  

**Settings/Other Options**
- *Notifications:* This setting will display any program messages to the status window.  
- *Retry Failed Download:*  If a download fails, this option will attempt to re-download it instead of moving on.  
- *Download Delay:* This is the delay in seconds between download requests.  Default is 5.  
- *Nicks:*  These menu options allow you to managed your nicknames for bots.  For example, instead of having to type `ThisIsAReallyLongBotName`, you could add a nickname such as `bot1` and use that when adding downloads to the queue.  

###**Known Issues**
- If you close the program while a download is running, the event to remove the current user from your trusted list
will not work.  In the event this happens, you can manually remove the user by going to `Options`>`DCC`>`Trusted` button.

###**Future Development**
- SEE TOP OF WIKI

###**Updates**
- 1/23: Bug fix in GetName() method.  
- 1/26: Bug fix in remote.ini: on denied download, %QueueComplete not reset preventing further downloads unless program restarted. 
- 6/1: Bug fix in remote.ini: extraneous separators (space and commas) at the end of the packet string would cause parsing error and return #null.






