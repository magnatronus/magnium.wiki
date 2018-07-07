## Command

```
magnium assets --dir {workspace}
```

## Overview

The assets command uses the TIcons CLI & module (see http://ticons.fokkezb.nl/) to generate a standard set of assets for an **Android** project. This step is optional, for Android only  and will only work if the TIcons module is correctly installed.

By default it works within the standard Magnium workspace and uses the **DefaultIcon.png** to generate a set of app icons and splash screens for an Android project.

It also has an optional param *--dir* which can be used to chnage where the command is run. THis has been put in so that Android assets can be generated as part of a CI build of a Magnium project. Below is an example taken from a Jenkins Execute Shell command.

```
echo "Generating Android Assets..."
mag assets --dir "$WORKSPACE/mag-build" 
```
