# Behaviour
- a mod has a unique `identifier`
- start:
    - load all saved (not cached!) mods and append to the selected list (disabled, "downloading")
    - the hive list is fetched, but already loaded mods will not be overwritten and be disabled
    - the saved mods homes are queried and the button state goes to (disabled, uptodate), (enabled, update available) or (enabled, retry + errormessage). The delete button is enabled after the transition.
    - new selected mods are appended (disabled, "downloading") and transition to (disabled, uptodate), (enabled, retry + errormessage). the delete button is enabled after the transition.
- each modspecific operation is appended to the pending list, the global ui is only active if the list is empty


# Code partitioning
