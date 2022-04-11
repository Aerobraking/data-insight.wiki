Welcome to the Data Insight.

First and foremost you will find documentation here about how to use this app and how to extent its functionality



# Extend the Apps Functionality:

The App consists out its **core** Code, which provides Abstract Classes and Interfaces to create Content for the app. 
In the moment this is consisting of the three following parts:

## New Workspace Entry:

## New Overview Data Type:

## New Feature:

Extend AbstractFeature class with a new unique entry in the FeatureType Enum.

Add class to FeatureList.ts

Create Component for it or use existing for it.

Create binding between your class and the component in maindWindow.ts with the created FeatureType Entry like so:

`app.component(FeatureType.FolderSize, featuresize);`



***
