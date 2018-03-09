# iTop version
We're currently developing for iTop 2.4.x and specifically the ITIL-version.

# Updates

## Branches, master and legacy
The current plan is to create a new branch for each iTop version which is not just a maintenance release.

This GitHub was created to host extensions which were made for iTop 2.3.x-releases. 

With the release of iTop 2.4.x:
- **master branch** is now being used to create a version which is fully compatible with 2.4.x-releases. As for version dependencies, we will raise them to the iTop 2.4.x version numbers, even it may not be necessary yet. This should serve us well in future development/compatibility.
- **legacy branch** contains the last updates for iTop 2.3.x series, but will not be updated anymore. It's here for those people who don't want to upgrade to iTop 2.4.x just yet.

Future:
- currently planned version for iTop seems to be 2.5.x, so we're not expecting major changes. *IF* we migrate, the same scenario as above will be used. Also, the legacy branch for 2.3.x will be completely removed.

## Goal
The goal is to keep supporting all extensions as long as they make sense. If iTop adds or removes a certain feature or changes datamodels, some extensions may become obsolete.

# Compatibility 
* development focus on the vanilla iTop installation.
* these customizations **might** not be compatible with other extensions (including official ones). 
* don't install both the Combodo Mail to Ticket and ours at the same time.
* no known issues with other official extensions 

# User support
These extensions are developed for internal use at the organization where I work. I'll be testing them, but there's no supported guaranteed. Most things will be small changes, e.g. making fields not read-only. 

Other changes will implement new classes which might not be supported in the future; depending on how things develop. Use those sort of extensions at your own risk.
 

