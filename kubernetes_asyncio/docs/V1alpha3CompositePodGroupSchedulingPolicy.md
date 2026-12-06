# V1alpha3CompositePodGroupSchedulingPolicy

CompositePodGroupSchedulingPolicy defines the scheduling configuration for a CompositePodGroup. Exactly one policy must be set.

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**basic** | **object** | basic specifies that the groups of this composite group should be scheduled independently. This field is immutable. | [optional] 
**gang** | [**V1alpha3CompositeGangSchedulingPolicy**](V1alpha3CompositeGangSchedulingPolicy.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


