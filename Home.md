Welcome to the MeetUp wiki!
# Meetup
(Insert App Name Here) is an app that allows for groups of up to ten people to quickly schedule a meeting. Each group member selects the hours of a day during which they are available, and the app returns the common times to the users.


## Audience
Who cares & why?
This app is designed for any group that wants to find a meeting time but has difficulties coordinating between the various members’ schedules or deciding on a time. 

## Experience
Run through the user experience/user stories
A user opens this app and selects both the desired duration of the meeting and the number of participants. Afterwards, each user selects the time during which they are available. When everyone finishes, the app will display a time that works for everyone.

Optional (A power user opens this app and…)
There’s a button to go back to the start of the app if they want to schedule another different meeting.

# Technical
## Data Models
No need to store data on the phone.
class...
## Views

GetStartedViewController.swift => SelectMembersViewController.swift => SelectDurationViewController.swift => CalendarViewController.swift => DisplayAvailableTimesViewController.swift

## Controllers/Routes
Setup: ViewController
Member choice: SetUpViewController
Duration choice: DurationViewController
CalendarViewController
CalendarTableViewCell

## Other
helper/service/CocoaPods/API/...

How Much We’re Planning On Getting Done Each Day:

Monday: Create a functional set up meeting page, select number of group members page, and select duration of meeting page. Create design document.

Tuesday: App Should:
Create the panel for users to select hours
Extract data from the user selected times
Store this data

Wednesday:
Compare multiple data sets
Give out an array of possible arrangements

Thursday:
If we have time, we may move it online?

Friday: Polish, make it look pretty
