Welcome to the data-insight wiki!



# Extend the App:

## New Workspace Entry:


## New Feature:

Extend AbstractFeature class with a new unique entry in the FeatureType Enum.

Add class to FeatureList.ts

Create Component for it or use existing for it.

Create binding between your class and the component in maindWindow.ts with the created FeatureType Entry like so:

`app.component(FeatureType.FolderSize, featuresize);`



***
