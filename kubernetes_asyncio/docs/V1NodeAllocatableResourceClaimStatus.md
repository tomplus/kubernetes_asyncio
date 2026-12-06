# V1NodeAllocatableResourceClaimStatus

NodeAllocatableResourceClaimStatus describes the status of node allocatable resources allocated via DRA.

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**containers** | **list[str]** | Containers lists the names of all containers in this pod that reference the claim. | [optional] 
**mapping** | [**list[V1NodeAllocatableMappedResources]**](V1NodeAllocatableMappedResources.md) | Mapping contains allocations through devices mapped in the device spec&#39;s &#x60;nodeAllocatableResources[...].mapping&#x60; field. This is used by kubelet for pod level and container-level cgroup enforcement. | [optional] 
**overhead** | [**list[V1NodeAllocatableOverheadResources]**](V1NodeAllocatableOverheadResources.md) | Overhead contains allocations through devices mapped in the device spec&#39;s &#x60;nodeAllocatableResources[...].overhead&#x60; field. This is used by kubelet for pod level and container-level cgroup enforcement. | [optional] 
**resource_claim_name** | **str** | ResourceClaimName is the resource claim referenced by the pod that resulted in this node allocatable resource allocation. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


