# space_facts module
This module is brought to you by Aahan in Space.
This module is open-source and not-for-profit.
It aims to give you space content in built into your python code.
# How to use
## Note - the terminal commands provided apply to Windows. If you are using another OS go to https://docs.python.org/3/installing/index.html?adlt=strict&toWww=1&redig=54D3567F806C4FB5BE403374A1A704F9
## Note the installation instructions below are for Python directly, support CPython coming soon.
## Installation
So first we'll start with installation.
You will need an installation of Python 3.5+.
You will also need to make sure you have pip installed.
To check / install pip, you need to head over to your Python installer.
Then click modify and check if the box that says pip is ticked.
If it is you can exit the windows, if it isn't tick the box and select next.
Then select install.
Now that you have pip you need to go to your OS's terminal.
Put:
```
python -m pip install space_facts
```
## Using it in python
Go to https://github.com/Aahan-in-Space/space_facts-module-for-python/wiki .
Then click on the available variables page.
Use your browser's in-page search feature to find available variables you can use
Variables will always start with s_ then the topic e.g.. Artemis1_ and then either sh(short - good for summaries) or lo(long - good for long descriptions)
So say we use the s_Artemis1_sh variable because we want our program to have a brief summary of Artemis 1.
We would make a  python program like this 
```
import space_facts as a
print(a.s_Artemis1_)
```
And your output would be:
```
Artemis 1 was a successful mission that was part of the Artemis Program. It was a successful test of new technologies designed to return humanity to the moon.
```
## Updating your module 
Astronomy is constantly changing.
That is why you will probably find the need to update the module.
This will contain more commands and updated information.
There will be bi-weekly updates.
So you will need to go to your OS's terminal and enter:
```
python -m pip install --upgrade space_facts
```
## Bugs / feature requests
If you encounter a bug please go to the GitHub repository: https://github.com/aahan-in-space/space_facts-module-for-python3 . Go to GitHub Issues and put "Issue - …".
If you are asking for a feature go to the above link, enter GitHub Issues and put "Feature - …".
## Encountering a security vulnerability 
If you encounter a security vulnerability report it at https://github.com/Aahan-in-Space/space_facts-module-for-python/security/advisories/new .
# Contributing
If you wish to contribute head over to the GitHub repository: https://github.com/Aahan-in-Space/space_facts-module-for-python . 
# Beta 
To become a beta user please go to the Beta mode section.
# Discontinuation
Please read the discontinuation section for discontinuation practices.
# Hope you enjoy!!!