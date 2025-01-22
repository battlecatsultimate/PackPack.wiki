# Change Log #25

<div align="right">

|             🌐 Language              |
|:------------------------------------:|  
| [🇰🇷 한국어](./Change-Log-%2325-ko-KR) |

</div>

## New BC Version Detection

Now the bot can automatically detect new BC version

<div align="center">

|  <img src="./image/CL25/00.png">   |
|:----------------------------------:|
| Changed event subscription section |

</div>

After assigning the channel, you can turn on this feature by clicking the button called `Notify New Version Detection`.
This will make the notify users whenever it could find new BC version in the assigned channel. Also, the bot has
a capability to send an additional message. This is separated from the message that is sent whenever the bot can detect
new event data. You can set the message by clicking the button called `Set Additional Message For New Version`. Keep in
mind that any mentions that are done in this message will DO notify users as well

|   <img src="./image/CL25/01.png">    |
|:------------------------------------:|
| Bot sending new version notification |

Once all set, the bot will send notification in the assigned channel like the picture above

### Potential Problem

New BC version detection feature is bound with event data post feature. Users need to activate the event data post
feature to receive notification of the new verison. This feature will be separated from the event data post feature,
allowing separated channels as well

---

<div align="center">

<[Next Change Log](./Change-Log-%2326) | [Previous Change Log](./Change-Log-%2323)>

</div>