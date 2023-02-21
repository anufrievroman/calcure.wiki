Calcure can sync with some cloud calendars in read-only regime. That is you can view your task and events, but not edit. To do that, you need to sync your .ics files to your computer and point calcure to it. Below are the steps to do that:


## Syncing .ics file to your computer

Install [vdirsyncer](https://vdirsyncer.pimutils.org/en/stable/index.html) to sync .ics files from your cloud calendar to your computer, for example, using:

```
pip install vdirsyncer
```

Create configuration file at `.config/vdirsyncer/config`. The example below is for Nextcloud server. For other servers, see the [tutorials here](https://vdirsyncer.readthedocs.io/en/stable/tutorials/index.html#servers). Note, that you must sync different calendars into different files, i.e. for example, if you have a personal and work calendars, you need to create different sync records. The example below shows typical records to sync two calendars, work and personal:

```
[general]
status_path = "~/.vdirsyncer/status/"


# Sync personal events:

[pair events_personal]
a = "events_personal_local"
b = "events_personal_remote"
collections = null

[storage events_personal_local]
type = "singlefile"
path = "~/.config/vdirsyncer/data/events_personal.ics"

[storage events_personal_remote]
type = "caldav"
url = "https://nextcloud.yourserver.com/remote.php/dav/calendars/admin/personal" # this points to personal calendar (not all calendars)
username = "..."
password = "..." # this is your app password in nextcloud


# Sync work events:

[pair events_work]
a = "events_work_local"
b = "events_work_remote"
collections = null

[storage events_work_local]
type = "singlefile"
path = "~/.config/vdirsyncer/data/events_work.ics"

[storage events_work_remote]
type = "caldav"
url = "https://nextcloud.yourserver.com/remote.php/dav/calendars/admin/work" # this points to work calendar (not all calendars)
username = "..."
password = "..." # this is your app password in nextcloud


# Sync tasks:

[pair tasks]
a = "tasks_local"
b = "tasks_remote"
collections = null

[storage tasks_local]
type = "singlefile"
path = "~/.config/vdirsyncer/data/tasks.ics"

[storage tasks_remote]
type = "caldav"
url = "https://nextcloud.yourserver.com/remote.php/dav/calendars/admin/tasks/"
username = "..."
password = "..." # this is your app password in nextcloud

```

After creating the config file, run the following to discover the config:
```
vdirsyncer discover
```
Agree to create all necessary files and folders and run the following to sync:
```
vdirsyncer sync
```
This should sync your tasks and events into `.config/vdirsyncer/data`. 


## Reading from .ics file in Calcure

Now add links to these files in your calcure config at `.config/calcure/config.ini`:
```
ics_task_files = /home/username/.config/vdirsyncer/data/tasks.ics
ics_event_files = /home/username/.config/vdirsyncer/data/events_personal.ics
```
If you want to sync more than one file, multiple files must be separated by a comma without a space, like this:

```
ics_event_files = /home/username/.config/vdirsyncer/data/events_personal.ics,/home/username/.config/vdirsyncer/data/events_work.ics
```

Run `calcure` and you should see the synced tasks and events. If nothing appeared, there must have been an error. Double check everything. If nothing helps, open an issue on github and provide your configs (without passwords), I'll try to help.

## Syncing periodically

To periodically update synced .ics files run (more details [here](http://vdirsyncer.pimutils.org/en/stable/tutorials/systemd-timer.html)):

```
systemctl --user enable vdirsyncer.timer
```

## Troubleshooting

- If there are any sync issues, try deleting all synced files and `.vdirsyncer` folder in your home directory. Then, restart from `vdirsyncer discover`.
- If calcure crashes with error `ValueError: A VCALENDAR must have at most one PRODID`, that means in your ics file there is more than one PRODID line. This sometimes happen in the Nextcloud. This is a known error, which occurs in vdirsyncer. This error is mostly fixed.
- If calcure crashes with error `ValueError: A VCALENDAR must have at least one PRODID`, there might be no PRODID line in your ics file, which may happen in icloud. If that occurs, please report in issues with an example of the ics file.
