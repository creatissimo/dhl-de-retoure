# ReturnOrder

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**receiver_id** | **string** | the receiver id of the return shipment |
**customer_reference** | **string** | The customer reference may be used to identify the original customer order. The first 30 characters are visibly printed on the returns label. | [optional]
**shipment_reference** | **string** | The shipment reference may be used to identify the returns shipment. It is not visibly printed on the returns label but only displayed in the returns overview of the Post &amp; DHL Business Customer Portal. | [optional]
**creation_software** | **string** | Is only to be indicated by DHL partners. | [optional]
**shipper** | [**\DHLDeRetoure\Client\Model\ContactAddress**](ContactAddress.md) |  |
**item_weight** | [**\DHLDeRetoure\Client\Model\Weight**](Weight.md) |  | [optional]
**item_value** | [**\DHLDeRetoure\Client\Model\Value**](Value.md) |  | [optional]
**customs_details** | [**\DHLDeRetoure\Client\Model\CustomsDetails**](CustomsDetails.md) |  | [optional]
**services** | [**\DHLDeRetoure\Client\Model\VAS**](VAS.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
