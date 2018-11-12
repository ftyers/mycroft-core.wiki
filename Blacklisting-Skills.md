To blacklist skills: 
Go to mycroft.conf file and add skills to blacklisted_skills:

```
// Directory to look for user skills
    "directory": "~/.mycroft/skills",
    // TODO: Old unused kludge, remove from code
    "stop_threshold": 2.0,
    // Enable auto update by msm
    "auto_update": true,
    // blacklisted skills to not load
    "blacklisted_skills": ["skill-media", "send_sms", "skill-wolfram-alpha", "alarm", "mycroft-reminder", "mycroft-alarm.mycroftai"],
    // priority skills to be loaded first
    "priority_skills": ["mycroft-pairing", "mycroft-volume"],
    // Time between updating skills in hours
    "update_interval": 1.0
  },
```
Add ENTIRE skills names, for example, to blacklist the alarm skill add: mycroft-alarm.mycroftai to the blacklist list like seen above.  