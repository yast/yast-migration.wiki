# How to Debug

This page contains hints how to debug some common migration problems.

## Offline Migration via SCC/SMT

:information_source: *Note: "offline" means the system state, the system is booted using the installation medium (installation/upgrade), "online" means the system is normally working (running system).*

### Things to Check

#### The Target System

YaST should upgrade the system to the same system as on the booted medium, e.g. if you boot SP1 it will upgrade to SP1, if you boot SP2 it will upgrade to SP2.

The relevant log message:

```
[Ruby] registration/registration.rb:191 Offline migration for: #<OpenStruct arch="x86_64",
identifier="SLES", version="15.2", release_type=nil>.
```

In this case the system will be upgraded to SLES-15-SP2.

#### Possible Migrations

YaST sends the target system to SCC/SMT and expects a list of possible migration paths. Usually there is just one possible migration, but in some cases it is possible to select from more, usually there are some differences in the add-ons. Example: "SLES + SUSE Manager 4.1" or "SLES + SUSE Manager 4.2 (BETA)".

The relevant log message:

```
[Ruby] registration/registration.rb:199 Received possible migrations paths: [[#<OpenStruct
product_type="base", version="15.2", product_class="7261", arch="x86_64", identifier="SLES",
product_orig="SLES", shortname="SLES15-SP2", ...]]
```

##### No Migration Found

When the registration server returns an empty list 

```
[Ruby] registration/registration.rb:199 Received possible migrations paths: []
```

then YaST displays an error popup "No migration product found". With empty list YaST cannot do much.

- When migrating via SCC then reassign the bug to the SCC team (use the "SUSE Customer Center (SCC)" component in bugzilla). 

  In Alpha/Beta phase make sure to use the [testing registration keys](https://confluence.suse.com/display/YAST/Registration+Codes) or Beta keys - the production keys used by customers are not allowed to migrate to Alpha/Beta products.
- When migrating via SMR/RMT make sure the target products are mirrored and available for migration (ask the bug reporter), if they are then reassign to the SMT/RMT team.