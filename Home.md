Welcome to the Data Insight.

First and foremost you will find documentation here about how to extent its functionality.


# Extend the Apps Functionality:

There are certain places in the code that you need to complement for new classes. These are marked with a **EXTEND APP: xxx** comment in the files, to easier know where to extend the code.

The App consists out its **core** Code, which provides Abstract Classes and Interfaces to create Content for the app. 
In the moment this is consisting of the following parts:

## New Workspace Entry (AbstractWorkspaceEntry)

This class contains all the necessary data for an item to be added to the workspace. To add an object to the workspace, it requires only a commit call to the Vue store anywhere in the source code (see Figure 25).
 
Vue automatically creates the appropriate component instance for the committed object. The component only needs to be registered once in Vue in the mainWindow.ts file beforehand. As a template for such a component the AbstractEntryComponent.vue file can be used. A component can also influence the workspace component directly. Using the WorkspaceViewIfc interface, various data can be requested from the workspace component and changes can be made. 

#### Add to the Code:

1. Create a AbstractWorkspaceEntry implementation an register the class: **EXTEND APP: Register AbstractWorkspaceEntry Classes**
2. Create a Vue Component for it (use the AbstractWorkspaceEntryComponent.vue as an example)
3. Register the component: **EXTEND APP: Import Workspace Entry Components**
4. Import the component: **EXTEND APP: Register Workspace Entry Components**

## New Overview Data Type (AbstractNodeTree & AbstractNode)

A tree structure in the Overview is represented by the AbstractNodeTree. This contains all associated nodes that are connected as AbstractNode instances in a tree structure. All child nodes of a node are uniquely identified by a string, which allows each node to be described by a path, for example "Documents/School/Tasks/Solution". All other data used for features is stored anonymously in the node, without the node class needing to know anything about it.

To implement support for a concrete tree structure, in this case a directory structure, the FolderNodeTree class is used, which implements the AbstractNodeTree class. This provides methods for managing the tree (see Figure 26), with nodes identified by paths. The FolderNodeTree class is responsible for loading the data for the tree structure from the file system and keeping it synchronized. To do this, the class uses a WebWorker that scans the directory in a separate thread and returns the paths found and feature data created. The scanning is outsourced to a WebWorker, as it can take a few seconds to complete, blocking the main thread and thus the UI.

#### Add to the Code:

1. Create a new AbstractNodeTree implementation
2. Create a new AbstractNode and AbstractLink implementation
3. Register the AbstractNode class: **EXTEND APP: register AbstractNode classes**
4. Create an instance of the Tree class and add it to the overview, **see addTrees() in the OverviewView.vue**

## New Feature (AbstractFeature)

A feature describes an attribute that is used to highlight the trees in color. A feature is characterized by two things: the data it aggregates for each node and how that data represents the nodes.
To create a feature, the AbstractFeature class must be implemented. It contains methods for controlling the node rendering. To further customize the rendering, a Vue component is associated with a feature class to display the control elements.

Data is collected recursively within the tree structure. Each node therefore has the data once for itself and for all nodes starting from it in the tree structure. For the collection of the files classes are available. These provide code that specifies how the data is collected. They are based on the abstract AbstractFeatureData class. The FeatureDataMedian class contains a numeric value for which the median is also calculated. This is used in the Overview for displaying the "Last Modified" feature. FeatureDataSum, on the other hand, calculates a sum, as used for the "File Amount" feature. Other types of data aggregation can be done by creating additional AbstractFeatureData implementations.

#### Add to the Code:

1. Create a new Feature Enum: **EXTEND APP: Create FeatureType for new AbstractFeature implementation**
2. Use the enum in your new AbstractFeature class
3. Add class to FeatureList.ts: **EXTEND APP: Register AbstractFeature implementation**
4. Create a Component for the Feature it (Use FeatureSizeComp.vue as an example, you can also use already available components)
5. Import component **EXTEND APP: Import Feature Component**
6. Register app at: **EXTEND APP: Register Features Component**
7. (Optionaly) Create a new FeatureDataType for the Feature: **EXTEND APP: Register new FeatureDataType Entries**

***

## Plugin (AbstractFeature)

The idea of a plugin is not to have to integrate every function in the program into the existing code, which would make it more and more complex. Instead, all the code for a function can be encapsulated in a class that has all the necessary accesses to the program. For this purpose, the AbstractPlugin class provides the WorkspaceViewIfc interface, for one thing. In addition, all input events of the program are forwarded to the plugin, so that they can optionally be locked for parts of the interface. This can be used to ensure that other actions do not interfere with the current action. Thus, when arranging elements in the workspace, it is prevented that another activity can be opened.

To start a plugin, a shortcut string can be defined in it, as well as a name and description, which are automatically listed in the help view of the program (see Figure 27). The domain property specifies whether the shortcut is always active (global), only in the workspace (ws) or only in the overview (ov). Alternatively, a plugin can be started at any point by calling the init() method of the object.

The AbstractPlugin class contains methods to start, execute, cancel, and complete an action, making it equivalent to the command design pattern. This can be used in the future to store a list of previous actions, as well as to undo them (Undo), as it is known from many programs with the keyboard shortcut Ctrl | CMD + Z.

So for a new action it can be sufficient to implement the AbstractPlugin class and finally define by which interaction of the user the command is started. Plugins can also be combined, in that a plugin starts other plugins to use their functions instead of having to implement them again itself.

#### Add to the Code:

1. Create a new AbstractPlugin implementation
2. Register class at: **EXTEND APP:register Plugin Files.**

***
