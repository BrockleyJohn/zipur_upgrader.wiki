# Upgrader Addon Overview

This addon aims to take away some of the hassle of applying version updates to a heavily customised Phoenix store. It comes in two variants: this Free Variant and the Pro/Co-op Variant which is available free to [Phoenix Code Co-op Members](https://phoenixcart.org/code_coop.php) and [sold on cartmart.uk](https://cartmart.uk/phoenix-upgrader-proco-p-28.html).

Both the free and pro variants apply the updates for a new phoenix version to your site and support you in finding aspects of the update that might break your site's customisation and avoiding that. The Pro/Co-op variant adds some features to save you manually copying files around and ensuring they go in the right place.

There are two areas of focus in the preparation for an update that involve looking at your site's implementation:
* comparing your site code to an unmodified set of the code at that version ("core") to identify any changes to core code and 
  * showing a code comparison so you can quickly see what the changes to the file are
  * making recommendations for restructuring those changes for the same result with minimum changes to core (e.g. moving to the active template, revert to original file contents if the change is format only or no longer required)
  * work item for keeping notes of the purpose of the change with the code so you don't have to figure it out again in future
  * work item status for keeping track of where you got to
  * (Pro/Co-op variant only) buttons to move a file's changes to the active template and/or revert a changed file to the core version
* comparing your changed and overridden core files to the list of changed files in a version update and
  * showing a code comparison so you can quickly see what the changes to the file are and what action you need to take
  * (Pro/Co-op variant only) button to apply new definitions in a language file in the update to your file override

The application of the Phoenix update is largely automated and any manual steps needed are highlighted
* run required SQL for any changes to database structure and configuration entries
* copy in files for update
* delete any files that are required to be deleted
* highlight follow-up actions (typically install new modules as required and run a security check to ensure file permissions are sensible)

## [Installation Guide](https://github.com/BrockleyJohn/zipur_upgrader/wiki/Upgrader-Installation-Instructions)
