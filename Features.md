### Main Features
At a basic level DefinedContent can be thought of as a Key / Value store. Allowing you to create a Key that represents a Content Item.

The Key simply allows you to uniquely identify a piece of Content. The value can be assigned in a number of ways:

#### Node Id
Literally DefinedContent allows you to store a static Node Id against a key.

This is not our recommend method of usage but it is possible to use DefinedContent as just a dedicated place to store your Key / Node Id pairs.

#### Another Key
You can point a key at another key. (This is actually quite an obscure usage and probably won't be used very much!)

You might set up several keys that all point to one key, anticipating that they might one day need to be separated. This would allow you to do that without updating any code.

#### XPath
This is the real power of DefinedContent and is our recommended way of using it.

DefinedContent allows you to store an XPath expression against a Key. This means that even if a node is deleted and recreated, or a node has a different Id in each environment then DefinedContent and XPath will do the work of working out the Ids. You have to do no more work other than defined your Keys / XPath and reference them. 

XPath can be either statically referenced from the Root or use the $currentPage variable, like those who have been using Umbraco for a while will be used to. See more on this in the [Usage](https://github.com/base33/Defined-Content/wiki/Usage) page.

### Advanced Features
As if all that functionality wasn't enough, DefinedContent can go even further!

#### Content Creation
Yes DefinedContent allows you to Create items that don't exist!

Content creation can be enabled on keys but requires that you provide the following information:

- A way to resolve the parent
-- Content Id
-- Another Key
-- XPath
- The Content Type (Document Type) of the Item
- The Name of the Item

<b>Default Property Values</b>

You can specify Default values for properties if necessary, for instance, if the Content Type you are creating has some mandatory properties.

These can either be specified by:

- Static value
- A Key
-- This allows you to get the Id from a Key and use that as value of a Property. This facilitates populating ContentPicker properties on a Content Item with a valid Id from the current environment.

<b>When is Content created?</b>

Content creation happens as part of the building of the DefinedContent cache. The cache is initialized whenever the first call to DefinedContent is made during the life of an application. We do not currently hook into any Umbraco Events.

#### XML Configuration
DefinedContent keys are each stored in an individual XML file. This allows you to copy the XML files easily between environments with a deployment.

These could even be distributed with other Umbraco packages. Obviously you would have to have DefinedContent listed as a dependency but this would allow you to ensure that any content items you needed were created automatically and give you a way to reference them.