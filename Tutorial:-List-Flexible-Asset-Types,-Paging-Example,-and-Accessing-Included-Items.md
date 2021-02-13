This tutorial covers listing the flexible asset types using the List Flexible Asset Types action. The action utilizes paging, making multiple page calls to the API to retrieve the entire listing of records. After each successive call to the API, the flow iterates through each returned Flexible Asset Type, then iterates through the related Flexible Asset Fields. Using the ID from the relationships, the flow then  accessess the Expanded Results in the Included items to retrieve the name of each field. In this example, the only action taken is to set a variables to the retrieved Flexible Asset Field's Name field to illustrate retrieving the data, however the resulting data could be piped into other actions to create inform those actions for a more purposeful Flow.

> **NOTE** This tutorial does not necessarily create the most efficient means of accessing or iterating through this particular dataset. It is done this way to illustrate some concepts. It would be far more efficient to use the List Flexible Asset Types action followed by a List Flexible Asset Fields action for each Type to gain access to and then iterate over each Flexible Asset Type's fields, rather than having the Flow's array filter action search the JSON array to find each included field's record by ID repeatedly.

### Source Power Flow

![Power Automate Flow Example](https://github.com/jeremyhodge/itglue-openapi/blob/master/docs/assets/images/Paging-and-Included-demo.png?raw=true)


### Source Power Flow Results

![Power Automate Flow Test Result](https://github.com/jeremyhodge/itglue-openapi/blob/master/docs/assets/images/Paging-and-Included-demo-results.png?raw=true)