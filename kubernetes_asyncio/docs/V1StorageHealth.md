# V1StorageHealth

StorageHealth contains storage backend health reported by a CSI driver on a node.

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**health_conditions** | [**list[V1StorageHealthCondition]**](V1StorageHealthCondition.md) | healthConditions are the adverse storage backend conditions reported by the CSI driver. At most 16 conditions may be reported. | [optional] 
**name** | **str** | name is the CSI driver name, matching CSINodeDriver.name. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


