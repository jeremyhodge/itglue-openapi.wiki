![List Domains Action](https://github.com/jeremyhodge/itglue-openapi/blob/master/docs/assets/images/Create-Flexible-Asset-Type-Important.png?raw=true)

### Description
Creates a new flexible asset type in your account. Returns the created object if successful.

Creating a new flexible asset type requires at least the first field to be defined in the nested Fields array (located under the advanced properties), and at least one field needs to be set as Use for Title and Show in List as well, or the server will generate an error.

![List Domains Action](https://github.com/jeremyhodge/itglue-openapi/blob/master/docs/assets/images/Create-Flexible-Asset-Type.png?raw=true)

Setting the quantity of Fields and each of those Field's settings dynamically during Flow execution is not possible using the Power Platform built in Array editor currently. To set up multiple fields dynamically, it is recommended to use the Action's built in Array editor to add the first field only, with **Show in List** and **Use for Title** set to _true_, then dynamically post the additional fields and settings using the Create a Flexible Asset Field Action. 

### Important Parameters

| Parameter Name | Description | Required | Acceptable Values |
|-|-|-|-|
| Name | The name of the new Flexible Asset Type | No | Integer |
| Description | The description for this new Flexible Asset Type. | No | Integer |
| Icon | The (font awesome) name of the icon to use for this new Flexible Asset Type. The name can be found by looking at the icon options under the Select Icon button on a new Flexible Asset Type in IT Glue.  | No | String |

### Advanced Parameters

| Parameter Name | Description | Required | Acceptable Values |
|-|-|-|-|
| Enabled | The current state of the Flexible Asset Type in IT Glue | No | **true** or **false** |
| In Menu | The new Flexible Asset Type should be displayed in the Side Navigation bar. | No | **true** or **false**  |
| Fields.*| See the Create a Flexible Asset Field Action for description of these properties. At a minimum, one field must be specified here with the settings 'Use for Title' and 'Show in List' set to **true** | Yes | Complex Object |

### Additional References
- [IT Glue Developer Documentation for the POST /flexible-asset-types API Endpoint](https://api.itglue.com/developer#flexible-asset-types-create)
- [IT Glue Developer Documentation for the POST /flexible-asset-fields API Endpoint](https://api.itglue.com/developer#flexible-asset-fields-create)
