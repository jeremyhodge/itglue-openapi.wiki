![List Domains Action](https://github.com/jeremyhodge/itglue-openapi/blob/master/docs/assets/images/List_Flexible_Asset_Types.png?raw=true)

### Description
Returns a list of flexible asset types in your account.

### Important Parameters
None.

### Advanced Parameters

| Parameter Name | Description | Required | Acceptable Values |
|-|-|-|-|
| Rows per Page | Number of data rows to return per page. Default of 50. Max of 1000. For more details on how to perform data paging in Power Automate with IT Glue, see page on data paging.| No | Integer |
| Page Number | The page number to return based on the page size set in Rows per Page. | No | Integer |
| Filter by ID | | No | integer |
| Filter by Name |  | No | string |
| Filter by Icon |  | No | string |
| Filter by Enabled | | No | **true** or **false** |
| Sort Order | Field by which to sort the results. | No | fieldName for ascending sort, -fieldName for descending sort (e.g. name or -name) | 
| Expand Results | Expand the returned data set to Include additional related data in the Included Object. | No | blank or flexible_asset_fields |


### Additional References
- [IT Glue Developer Documentation for the GET /flexible-asset-types API Endpoint](http://api.itglue.com/developer#flexible-asset-types-index)
