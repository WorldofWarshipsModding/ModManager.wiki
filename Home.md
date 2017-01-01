# Desired UX

## Startup

### load saved moddata:
- [x] insert into selectedMods
- [ ] ensure last download went smooth, otherwise restart
- [ ] fetch modhome, check version, enable update button if necessary


### fetch list from hive:
- [x] wait with parsing util load complete
- [x] use loaded mod when already present
- [x] display
- [ ] make display fancy


## user events

### click install:
- [x] disable the button
- [x] add to selected mods (downloading)
- [ ] load modhome, retrieve archive and version
- [ ] remove downloadingtag, add local version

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