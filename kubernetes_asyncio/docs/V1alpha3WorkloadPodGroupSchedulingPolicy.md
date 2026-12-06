# V1alpha3WorkloadPodGroupSchedulingPolicy

WorkloadPodGroupSchedulingPolicy defines the scheduling policy for a group of pods managed by a workload controller. Exactly one policy must be set.

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**basic** | **object** | basic specifies that standard, pod-by-pod Kubernetes scheduling behavior should be used. | [optional] 
**gang** | [**V1alpha3WorkloadPodGroupGangSchedulingPolicy**](V1alpha3WorkloadPodGroupGangSchedulingPolicy.md) |  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


