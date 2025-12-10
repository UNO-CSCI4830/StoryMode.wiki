
----------------------------------------------------------------------------------------------------------------------------------------------

Bug Management

This page explains how our group handled bugs and issues that came up while working on the project. We kept our process simple so everyone knew what to do when something broke and who was fixing it.

----------------------------------------------------------------------------------------------------------------------------------------------


How We Report Bugs

Whenever someone found a bug, we talked about it in Discord or brought it up during our meetings. This made it easy for everyone to quickly see the problem and help figure out what was causing it.

When reporting a bug, we usually discussed:

	•	What the bug is

	•	How to reproduce it

	•	What we expected to happen

	•	What actually happened

	•	Screenshots if needed

	•	Who should fix it

We also labeled bugs based on how serious they were (low, medium, high, or critical).

----------------------------------------------------------------------------------------------------------------------------------------------

Bug Severity Levels

	•	Critical: Breaks the app completely; prevents use

	•	High: Major features do not work correctly

	•	Medium: Feature works but inconsistently or with minor issues

	•	Low: Cosmetic or small issues

----------------------------------------------------------------------------------------------------------------------------------------------

Fixing and Closing Bugs

Once a bug was mentioned in Discord:

	•	Someone familiar with that part of the project usually volunteered to fix it

	•	We talked through what was happening and what might have caused it

	•	The person working on it tested the fix and let everyone know when it was fixed or if they needed more help

----------------------------------------------------------------------------------------------------------------------------------------------

Azure Connection Issues

One of the biggest problems we ran into was with Azure. Azure required every team member’s IP address to be added to the firewall rules before they could connect to the database.

This caused:

	•	Multiple members not being able to connect (only the database team could access it reliably)

	•	Errors connecting the backend to the database

	•	Errors when trying to run or test certain features

To fix this, we ended up using Docker with a temporary database that had similar tables. This avoided the constant IP whitelisting problems. This was easily the most persistent issue we dealt with.

----------------------------------------------------------------------------------------------------------------------------------------------

Other Common Bugs

Some other bugs we handled included:

	•	Frontend components not rendering

	•	API requests failing due to CORS or connection errors

	•	Small UI glitches

	•	Database schema mistakes or missing data

	•	Incorrect environment labels

	•	SQL differences between SQLite and Azure


We handled all of these using the same communication process through Discord.

----------------------------------------------------------------------------------------------------------------------------------------------

Why This Matters

Having this bug process helped us stay organized and made it easier to track who was working on what. It also prevented us from losing track of problems and made communication much easier for the whole team.

----------------------------------------------------------------------------------------------------------------------------------------------

