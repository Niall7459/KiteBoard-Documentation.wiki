
This page is for developers who wish to integrate KiteBoard functionality into their plugins or extend KiteBoard's built in features.

The examples on this page are only available on KiteBoard versions 3.1 and above.

## Contents:
- [Getting Started](#Getting-Started)
  - [Download and Install the API](#Download-and-install-the-API)
  - [Importing with Maven](#Importing-with-maven)
  - [Importing with Gradle](#Importing-with-gradle)
  - [Preparing your Plugin](#Preparing-your-plugin)
- [Accessing the API](#Accessing-the-API)
  - [The KiteBoard Interface](#KiteBoard-Interface)
- [Managing Groups](#Managing-Groups)
  - [Retrieving a group](#Retrieving-a-group)
  - [Group information](#Group-information)
- [Managing Criteria](#Managing-criteria)
  - [Criteria registry](#Criteria-Registry)
  - [Criteria factories](#Criteria-factories)
  - [Creating a custom criteria](#Creating-a-custom-criteria)
  - [Traversing criteria](#Traversing-criteria)
- [Managing Users](#Managing-users)
  - [Retrieve a user](#Retrieve-a-user)
  - [Supported user operations](#Supported-user-operations)



- [Best Practices](#Best-practices)


## Getting started
### Download and install the API
You must first get a copy of the KiteBoard API from the [releases](https://github.com/Niall7459/KiteBoard-Documentation/releases) page.

Install the jar file as a dependency in your local maven repository:
```shell
mvn install:install-file 
-Dfile=kiteboard-api-1.0-SNAPSHOT.jar 
-DgroupId=net.kitesoftware
-DartifactId=kiteboard-api 
-Dversion=3.1 
-Dpackaging=jar 
-DgeneratePom=true
```

### Importing with Maven
```xml
<dependency>
  <groupId>net.kitesoftware</groupId>
  <artifactId>kiteboard-api</artifactId>
  <version>3.1</version>
</dependency>
```

### Importing with Gradle
```groovy
repositories {
    mavenLocal()
}

dependencies {
    compileOnly "net.kitesoftware:kiteboard-api:3.1"
}
```
### Preparing your Plugin
If you intend to use the KiteBoard interface, you must ensure that it is loaded before for your plugin to access. You can enforce this by adding it as either a depend or a softdepend in your plugin YAML file.

**If your plugin cannot run without KiteBoard**
```yaml
depend:
 - "KiteBoard"
```

**If your plugin can run without KiteBoard, but some features depend on it**
```yaml
softdepend:
 - "KiteBoard"
```

## Accessing the API
The KiteBoard Interface is provided to third-party applications using the ServicesManager. It is recommend that you check the Service Registration exists before attempting to access methods from the KiteBoard Interface.

```java
package org.example;

import net.kitesoftware.board.KiteBoard;
import org.bukkit.plugin.RegisteredServiceProvider;
import org.bukkit.plugin.java.JavaPlugin;

public class ExamplePlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        RegisteredServiceProvider<KiteBoard> serviceProvider =
                getServer().getServicesManager().getRegistration(KiteBoard.class);

        if (serviceProvider == null) {
            return;
        }

        KiteBoard kiteBoard = serviceProvider.getProvider();
    }
}
```
### KiteBoard Interface
The KiteBoard Interface serves as the entry point for third-party applications to interact with the main KiteBoard components.

## Managing groups
### Group Types
**Table 1**: Available values on enumeration `GroupType`

| Name                 	| Description                                                   	| Since 	|
|----------------------	|----------------------------------------------------------------	|-------	|
| GroupType.SCOREBOARD 	| Refers to the on-screen sidebar displayed to users             	| 1.0   	|
| GroupType.TABLIST    	| Refers to the player list section displayed when pressing tab. 	| 2.0   	|

Get an instance of the Group Manager
```java
GroupManager groupManager = kiteBoard.getGroupManager();
```

### Retrieving a group

Since group's of different types may share the same name, the GroupType value is required to rule out any ambiguity.
```java
Optional<Group> result = groupManager.getGroup("main_board", GroupType.SCOREBOARD);
```
### Group information

**Table 2**: Public methods on class `Group`

| Method 	| Description 	| Return type 	|
|--------------	|-------------------------------------	|-------------	|
| getName 	| Get the group name 	| String 	|
| getCriteria 	| Get the group's criteria 	| Criteria 	|
| getType 	| Get the group's type 	| GroupType 	|
| getShowDelay 	| Get the group's show delay in ticks 	| Int 	|
| getPriority 	| Get the group's priority 	| Int 	|

**Group criteria**

The getCriteria method returns an object of type Criteria. If the group is configured with a nested criteria or multiple criteria, it's likely the return type is a `CriteriaGroup`, see [Traversing criteria](#Traversing-criteria)

## Managing Criteria
### Criteria Registry
```java
CriteriaRegistry criteriaRegistry = kiteBoard.getCriteriaRegistry();
```
**Registering a criteria with an identifier and factory:**
```java
criteriaRegsitry.registerCriteria(id, factory);
```

**Unregistering a criteria by it's identifier:**
```java
criteriaRegistry.unregister(id);
```

**Internal criteria**

**Table 3**: Default criteria provided by KiteBoard

Note: Mutable criteria cannot be unregistered or constructed via a factory.
| Identifier 	| Description 	| Mutable 	|
|------------	|---------------------------------------------------------------	|---------	|
| PERMISSION 	| Permission based criteria, see [[Assignment Criteria]] 	| YES 	|
| WORLD 	| World based criteria, see [[Assignment Criteria]] 	| YES 	|
| EVENT 	| Event based criteria, see [[Assignment Criteria]] 	| YES 	|
| COMPOSITE 	| Group criteria, see [[Assignment Criteria#Advanced-criteria]] 	| NO 	|


### Criteria Factories
To register a custom criteria class, you need to build a factory that will provide a new instance of your class from a specified configuration file

**Creating a criteria factory:**

Criteria factories can be expressed as a Java 8 lambda.
```java
// Style 1, Method reference 
Criteria.Factory<MyCriteria> factory = MyCriteria::new;

// Style 2, Lambda
Criteria.Factory<MyCriteria> factory = (config) -> new MyCriteria(config);
```

### Creating a custom criteria
KiteBoard provides the AbstractCriteria class you can use to build your own criteria. It provides access to the configuration section of the criteria. Separate criteria instances exist for separate configurations and no Criteria instance will be used over different configurations.

This means you can do processing within the constructor instead of in the `isMet` method to reduce overhead at runtime.

**Custom criteria example**

This example creates a custom criteria which will return true when the player's name is equal to the one in the configuration:

```java
public class PlayerCriteria extends AbstractCriteria {
    public PlayerCriteria(ConfigurationSection config) {
        super("PLAYER", config);
    }

    @Override
    public boolean isMet(KiteUser kiteUser) {
        return kiteUser.getPlayer().getName()
                .equals(getConfiguration().getString("player"));
    }

    @Override
    public String toString() {
       return "Player (name = " + config.getString("player") + ")";
    }
}
```

This criteria needs registering with the CriteriaRegistry before it can be used in a KiteBoard configuration:

**Notes:**
- Criteria should make sure they have a defined toString method that describes the criteria.
- Criteria identifier's should always be in upper case, and prefer underscores over spaces

**Table 4** Identifier naming rules.
| Identifier 	| Allowed 	|
|-------------	|---------	|
| PLAYER 	| YES 	|
| PLAYER_NAME 	| YES 	|
| PLAYER NAME 	| NO 	|
| Player_Name 	| NO 	|
| Player 	| NO 	|


```java
kiteBoard.getCriteriaRegistry().registerCriteria("PLAYER", PlayerCriteria::new);
```

**Using the criteria within a group configuration:**

Our new criteria can be used within any group configuration file using the standard criteria format as such:

```yaml
criteria:
  1:
    type: IDENTIFIER
    option1: ..
    option2: ..
```

For our custom criteria the configuration will look like this:

```yaml
criteria:
  1:
    type: PLAYER
    player: "Notch"
```

**Checking the criteria has been registered at runtime.**

KiteBoard will log all registered criteria in the console as they are being registered.

```
[KiteBoard] Registered criteria 'PLAYER'
```

**Supplying dependencies to a criteria via constructor using a factory.**
```java
Logger logger = ...
MyPlugin plugin = ...

Criteria.Factory<MyCriteria> factory = (config) -> {
    return new MyCriteria(config, logger, plugin);
}
```

### Traversing criteria

Since criteria may contain sub-criteria, it's important to check this when traversing all the criteria in a group.
```java
Criteria criteria = group.getCriteria();
traverse(criteria)

private void traverse(Criteria criteria) {
  if (criteria instanceof CriteriaGroup) {
    CriteriaGroup group = (CriteriaGroup) criteria;
    for (Criteria subCriteria : group) {
      traverse(criteria);
    }
  } else {
    System.out.println(criteria);
  }
}
```

## Managing Users
The KiteUser class is used to represent players in a KiteBoard context. Methods involved with setting, getting groups for players are within this class.

### Retrieve a user

```java
KiteUser user = userManager.getUser(player.getUniqueId());
```

User's represent a Player

```
// get the native player
Player bukkitPlayer = user.getPlayer();
```

### Supported user operations
Some methods are currently only supported with certain GroupType values in mind. Attempting to invoke a method with an unsupported group type will throw an UnsupportedOperationException.

**Table 5** supported `GroupType` operations on class `KiteUser`
| Name              	| GroupType.SCOREBOARD 	| GroupType.TABLIST 	|
|-------------------	|----------------------	|-------------------	|
| refreshGroup     	| Supported            	| Supported         	|
| setGroupOverride  	| Supported            	| Supported         	|
| isGroupOverridden 	| Supported            	| Supported         	|
| isGroupEnabled    	| Supported            	| Unsupported       	|
| setGroupEnabled   	| Supported            	| Unsupported       	|
| getCurrentGroup   	| Supported            	| Unsupported       	|

**Refreshing a user's groups**

Refresh a specific group type:
```java
user.refreshGroup(GroupType.SCOREBOARD);
```
See [Table 1: Group Types](#Group-types) for available group types.

Refreshing all a user's groups:

```java
user.refreshGroups();
```

**Get the current assigned group**

This methods get's the users current group from the specified GroupType. This method will return the group of an overridden GroupType as well, to check if a group is overridden, see [Checking if a group is overridden](#Checking-if-a-group-is-overridden)

```java
user.getCurrentGroup(groupType);
```
See [Table 1: Group Types](#Group-types) for available group types.

**Code example:**
```java
Optional<Group> group = user.getCurrentGroup(GroupType.SCOREBOARD);

if (group.isPresent()) {
  // user has a scoreboard.
  if (user.isGroupOverridden(GroupType.SCOREBOARD)) {
    user.getPlayer().sendMessage("Override scoreboard: " + group.getName());
  } else {
    user.getPlayer().sendMessage("Assigned scoreboard: " + group.getName());
  }
} else {
  // no scoreboard assigned.
  user.getPlayer().sendMessage("You do not have a scoreboard");
}
```


**Overriding a group**

Overriding a group disables the automatic group updating provided by KiteBoard. Whilst a group is overridden user's will not receive any different groups for the overridden group type. This means that features such as event triggers will also not execute.

Note: There is no need to first check the result of isGroupEnabled, KiteBoard will do this internally on all methods before attempting to make changes.

```java
user.setGroupOverride(groupType, group);
```

See [Retrieving a group](#Retrieving-a-group)

Example
```java
Optional<Group> result = kiteBoard.getGroupManager().getGroup("main_board", GroupType.SCOREBOARD);

if (result.isPresent()) {
    user.setGroupOverride(GroupType.SCOREBOARD, result.get());
}
```
**Checking if a group is overridden**

```java
user.isGroupOverridden(groupType);
```

See [Table 1: Group Types](#Group-types) for available group types.

**Code Example**
```java
if (user.isGroupOverridden(GroupType.SCOREBOARD)) {
  //scoreboard is overridden
}
```


**Removing an overridden group**

```java
user.setGroupOverride(groupType, null);
```
See [Table 1: Group Types](#Group-types) for available group types.

**Code example:**
```java
//reset the tablist group
user.setGroupOverride(GroupType.TABLIST, null);
```

**Enabling or disabling a group**
Note: this refers to user-level toggling system, not the configuration options in config.yml

```java
user.setGroupEnabled(groupType, boolean);
```
See [Table 1: Group Types](#Group-types) for available group types.

**Code example:**
```java
// Enable the scoreboard
user.setGroupEnabled(GroupType.SCOREBOARD, true);
```

**Checking if a group is enabled**

Note: this refers to user-level toggling system, not the configuration options in config.yml

```java
user.isGroupEnabled(groupType);
```

See [Table 1: Group Types](#Group-types) for available group types.

**Code example:**
```java
// check if the scoreboard is enabled
if (user.isGroupEnabled(GroupType.SCOREBOARD)) {
    //scoreboard is visible
}
```


### Best Practices
- Criteria identifier's are always upper case.
- Criteria should always override the toString method.
- Application's should prefer use of the Criteria API over the User API when handling Group assignment, doing so allows proper intended functionality through the priority and criteria system.
- Avoid calling KiteUser#refreshGroups() very frequently. The internal group updater should be fast enough to update groups.
- Do not implement interfaces when an abstract class exists. e.g Never implement the Criteria, always extend the AbstractCriteria class.
