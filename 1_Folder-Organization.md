### Base folder

The base directory is to be kept tidy at all times. Nothing but data and outputs to be accessed by multiple users are to be kept here, alongside private folders.

### Project folder

Recommended to add a file README.txt at each subfolder level, when needed, reporting BRIEF descriptions, exceptions, issues, etc A project folder should be self-contained. Only 'recruitment' subfolder may contain subject identifying information

```
    <PROJECTNAME>
    ├── Data
    │   ├── Raw
    │   │   └──<subjectID>..     
    │   └── Derivatives 
    │       └──....
    │   
    ├── Docs
    │   ├── Ethics
    │   │   └──...
    │   ├── Procedures 
    │   │   └──[!] If in Github wiki place a README.txt with link
    │   └── Recruitment
    │       └──[!] May contain Identifying information. 
    │   
    ├── Scripts
    │   ├── Analysis
    │   ├── Experiment 
    │   ├── ...
    │   └──[!] This should be a clone to a Git repository 
    │   └──[!] Whenever possible, use relative pathing to access
    │
    ├── Stimuli 
    │   └──[!] User should be able to identify which files were used in experiment
    │
    └── Misc 
        └── utilities and/or unorganized stuff mostly for your own use. 
``` 