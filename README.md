# Minder remediation experiment

I tried Minder on a toy repo ([goschedule](https://github.com/anirudh240/goschedule)) to see how remediation works from a user's side.

## What I did
1. Added the `secret_scanning` rule type and created a profile with remediation on.
2. Applied the profile, and Minder enabled secret scanning on the repo.
3. Turned secret scanning OFF in the GitHub settings.
4. Ran `minder profile status list` and it showed the rule failing.
5. Reloaded the GitHub settings page and secret scanning was back ON.
6. Ran the status command again and it showed passing.

## What I noticed
when I turned secret scanning off,  MINDER put it back on within moments. thats what the profile asked for, but I only found out because I reloaded the GitHub page and saw the toggle had flipped back. The terminal still showed the old failing result at that point, and nothing told me a change was coming or had been made.

i feel like secret scanning is the simplest case since it's one toggle. it made me think about remediations that do more like opening a PR that adds files, where you want to see the change before it's applied. thats what i'd  like to work on = showing what a remediation will change and letting the user approve it first.


# MY DEMO 


https://github.com/user-attachments/assets/33c7ee54-7b10-40b5-9d80-cd0f503cba0b

