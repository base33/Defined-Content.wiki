## Main Methods

        //DefinedContent.Id will throw an exception if the key is not found
	int homeNodeId = DefinedContent.Id("home");

	//DefinedContent.TypedContent will return an IPublishedContent object for the id returned by the given key
	//Again this will throw an Exception if the key is not found
	IPublishedContent newsNode = DefinedContent.TypedContent("news");


	//To avoid throw exceptions for missing keys there is a TryGetId method which returns a nullable int
	//This can be used to check for the presence of a key without wrapping a call in a Try / Catch
	IPublishedContent blogNode = null;
	int? blogNodeId = DefinedContent.TryGetId("blog");
	if (blogNodeId.HasValue)
	{
		blogNode = Umbraco.TypedContent(blogNodeId.Value);
	}