# V1alpha3ShareableSummaryStatus

ShareableSummaryStatus reports aggregate capacity for a pool that contains devices with AllowMultipleAllocations.

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**capacity** | [**list[V1alpha3ShareableCapacityStatus]**](V1alpha3ShareableCapacityStatus.md) | Capacity reports aggregate total, consumed, and available amounts per shareable capacity key across the pool. | [optional] 
**fully_available_devices** | **int** | FullyAvailableDevices is the number of shareable devices with no capacity consumed. | 
**partially_available_devices** | **int** | PartiallyAvailableDevices is the number of shareable devices with some but not all capacity consumed. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


