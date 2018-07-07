Magnium, as of version **1.2.5**, has been updated so that it can be used in a Jenkins build. This page gives an example of how this can be set up, taking a Magnium project from SCM, transpiling it , generating any assets required, building it with  the Titanium CLI and then uploading it to Hockeyapp.

This will take the form of a Jenkins FreeStyle project and follows a project that I have already set up for an Android Magnium app.

For the Hockeyapp upload you will need to add the Hockeyapp Jenkins plugin.

## Steps
Create a new Freestyle project then add the following steps.

### Source Code Management
In this section set up the GIT repo details to obtain the code/branch you want to use.

### Build
In this section add the following 3 *Execute Shell* commands in the shown order.

#### Execute shell
```
echo "Running Magnium Project Build......"
mag build "$WORKSPACE" --ci
```

The Magnium CLI will build the project in the specified workspace into a sub directory called **mag-build**

#### Execute shell
```
echo "Generating Android Assets...."
mag assets --dir "$WORKSPACE/mag-build"
```

This will generate a standard set of Android assets(app icons and Splash screens) in the **mag-build** directory using the project DefaultIcon.png.

**NB:** This step is optional, as you may have your assets already included in your project. And the [TIcons](http://ticons.fokkezb.nl/) module needs to be installed for it to work correctly.

#### Execute shell
```
echo "Generate Titanium Android App..."
ti build -p android --log-level info --target dist-playstore --keystore "$WORKSPACE/mag-build/distro.p12" --store-password 12345678 -d "$WORKSPACE/mag-build" -O "./dist"
```

This last step uses the Ti CLI to generate a build suitable for upload to Hockeyapp in a **dist** directory in the project Workspace.

### Post-build Actions
In this section add an **Upload to Hockeyapp** action, fill in the details to upload to Hockeyapp using

- **dist/*.apk**

as the App file entry.

## Run the Build
All being well, when the build is run it should get the requested source from your SCM repo, transpile it using the Magnium CLI, generate any required Android assets then use the Titanium CLI to generate the Android app.

When the build is done it will copy it to Hockyapp.
