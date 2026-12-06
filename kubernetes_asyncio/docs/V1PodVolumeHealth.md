# V1PodVolumeHealth

PodVolumeHealth contains health information for a volume used by a pod, reported by the CSI node plugin via the kubelet.

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**health_conditions** | [**list[V1VolumeHealthCondition]**](V1VolumeHealthCondition.md) | conditions is the set of adverse conditions reported by the CSI node plugin for this volume on this node. At most 16 conditions may be reported. | [optional] 
**last_transition_time** | **datetime** | lastTransitionTime is when the current set of conditions first appeared. | [optional] 
**name** | **str** | name matches an entry in pod.spec.volumes. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


