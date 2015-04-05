## Defined Content

### What is DefinedContent?
DefinedContent is a plugin for [Umbraco](http://www.umbraco.com) that solves the problem of hard coding Node Ids in templates and C# code. 

### The Problem
Quite often we find ourselves needing to reference a particular page in our site structure for one reason or another. This often leads to people having to reference the Node Id of a particular page.

Many people who use Umbraco will have seen code such as this:

    @{
        int searchPageId = 1234;
        var searchPage = Umbraco.TypedContent(searchPageId);
    }
    <a href="@searchPage.Url">Go to search page</a>

Whilst the code above is completely valid, it has a number of problems:

- The Node Id of the search page might change, if the page gets deleted then it would need to be recreated, which would result in a different Node Id.
- If we are running our site in multiple environments then it may be the Node Id of our page is different per environment.
- If we have lots of hard coded references to the page in question and the Node Id changes, we have to update each  reference manually. 

### Existing Solutions
I have seen a number, and indeed used, a number of solutions to the problem. None of them complete satisfactory.

#### Constants class:

    public class NodeIdConstants
    {
        public const int SearchPageId = 1234;
    }

This class solves the problem of updating lots of references to the same Id, because we only have the Id in one place and then we refer to the NodeIdConstants.SearchPageId constant when we need to get the Id of the search page.

It does, however, prove difficult to manage the Ids if they change between environment because you will end up either having to put the source file for this class in the App_Code folder or update it when you are doing a build for a new environment.

#### Dictionary Items:

More recently I have been using Dictionary items to store Node Ids in. 

At a very basic level you could use DefinedContent as a place to store your Node Ids. 


