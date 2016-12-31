# Desired UX

## Startup

### load saved moddata:
- [ ] insert into selectedMods
- [ ] ensure last update went smooth, otherwise restart
- [ ] fetch modhome, check version, enable update button if necessary


### fetch list from hive:
- [ ] wait with parsing util load complete
- [ ] upload loaded mod when already present
- [x] display


## user events

### click install:
- [x] disable the button
- [ ] add to selected mods (pending)
- [ ] load modhome, retrieve archive and version
- [ ] remove pending tag, add local version, mark as "save-able"

### click update:
- [ ] disable update button
- [ ] start update
- [ ] enable remove button

### click remove:
- [ ] disable pending updates (CancellationToken!)
- [x] remove from selectedMods
- [ ] keep/purge local data?

### click deploy (global):
- [ ] ensure no updates are running
- [x] disable global ui
- [ ] disable modspecific ui
- [x] create res_mods from downloaded packages
- [x] deploy to WoWS
- [ ] enable ui

### click update (global):
- [ ] ensure no updates are running
- [ ] disable global ui
- [ ] disable modspecific ui
- [ ] reload list from hive
- [ ] enable ui