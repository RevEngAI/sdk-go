# ListIOCsOutputBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Iocs** | [**[]AnalysisIOC**](AnalysisIOC.md) | Indicators of compromise of the analysis&#39;s binary: those the latest report-analysis run found, then those users added. An indicator whose source does not resolve to a function is still listed, without function details. | 

## Methods

### NewListIOCsOutputBody

`func NewListIOCsOutputBody(iocs []AnalysisIOC, ) *ListIOCsOutputBody`

NewListIOCsOutputBody instantiates a new ListIOCsOutputBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListIOCsOutputBodyWithDefaults

`func NewListIOCsOutputBodyWithDefaults() *ListIOCsOutputBody`

NewListIOCsOutputBodyWithDefaults instantiates a new ListIOCsOutputBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIocs

`func (o *ListIOCsOutputBody) GetIocs() []AnalysisIOC`

GetIocs returns the Iocs field if non-nil, zero value otherwise.

### GetIocsOk

`func (o *ListIOCsOutputBody) GetIocsOk() (*[]AnalysisIOC, bool)`

GetIocsOk returns a tuple with the Iocs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIocs

`func (o *ListIOCsOutputBody) SetIocs(v []AnalysisIOC)`

SetIocs sets Iocs field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


