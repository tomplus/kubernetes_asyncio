# V1alpha3WorkloadReference

WorkloadReference references the Workload object together with the template that was used to create a particular PodGroup.

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**template_name** | **str** | templateName is the name of a template within the Workload object that was used to create a pod group. It must be a DNS label. This field is required. | 
**workload_name** | **str** | workloadName is the name of the Workload object that contains a template that was used when creating a pod group. It must be a DNS name. This field is required. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


