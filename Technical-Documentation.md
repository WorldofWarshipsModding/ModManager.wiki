# Behaviour
- a mod has a unique `identifier`
- start:
    - load all saved (not cached!) mods and append to the selected list (disabled, "checking for updates")
    - the hive list is fetched, but already loaded mods will not be overwritten and be disabled
    - the saved mods homes are queried and the button state goes to (disabled, "up to date"), (enabled, "update available"), (enabled, "check for updates" (if the update failed but the local version is ok)) or (enabled, "retry" (if the update failed and the local version is not ok)). the delete button is enabled after the transition.
    - new selected mods are appended (disabled, "downloading") and transition to (disabled, "up to date"), (enabled, "update available" (if the download failed but a local version is ok)), (enabled, "retry" (if the download failed but the local version is not ok)). the delete button is enabled after the transition.
- each modspecific operation is appended to the pending list, the global ui is only active if the list is empty



# Code partitioning
