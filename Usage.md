### Referencing DefinedContent

Most operations you will need to perform can be accessed through static methods on the DefinedContent class.
This exists in a namespace called DefinedContent.

You will either need to add a using statement at the top of a class or template:

<b>C# class</b>

	using DefinedContent;

<b>Razor View</b>

	@using DefinedContent;

If, like me, you're lazy and don't want to have to reference DefinedContent at the top of every view then you can add it to the Web.config file FOUND IN THE \Views FODLER of your Umbraco project (not the one in the root of the project), under the \<namespaces\> node:

	<system.web.webPages.razor>
			<namespaces>
				...
				<add namespace="DefinedContent"/>
			</namespaces>
		</pages>
	</system.web.webPages.razor>

### Main Methods

#### DefinedContent.Id

	int homeNodeId = DefinedContent.Id("home");

This static method will return an integer containing the id of the passed key.

This method will throw an Exception if the Key cannot be found.

#### DefinedContent.TypedContent

	IPublishedContent newsNode = DefinedContent.TypedContent("news");

This static method will resolve the Node Id of the passed Key and return the associated IPublishedContent object. We use the TypedContent() method of the UmbracoHelper class, created from the current UmbracoContext. 

This method will throw an exception if the Key cannot be found.

#### DefinedContent.TryGetId

	IPublishedContent blogNode = null;
	int? blogNodeId = DefinedContent.TryGetId("blog");
	if (blogNodeId.HasValue)
	{
		blogNode = Umbraco.TypedContent(blogNodeId.Value);
	}

This static method will attempt to resolve the Node Id of the passed Key. It returns a nullable integer, allowing you to check if Node Id resolution completed successfully.

This method will not throw any exceptions.

### Calling without a full UmbracoContext (WebApi / Custom Page)

When in a WebApi or on a Custom Page the UmbracoContext.Current.PageId property will be null. This means that if we are using a relative XPath expression to resolve a Key then DefinedContent will not be able to resolve the $currentPage variable in the XPath expression.

In this case you must tell DefinedContent what you want it to use as the current page. All of the above methods have an overload that allows you to pass in the integer of the current page:

	DefinedContent.Id("key", 1234);
	DefinedContent.TypedContent("key", 1234);
	DefinedContent.TryGetId("key", 1234);

This will tell DefinedContent to use 1234 as the $currentPage.