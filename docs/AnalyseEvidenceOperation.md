# AnalyseEvidenceOperation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Config** | Pointer to [**EvidenceSandboxConfig**](EvidenceSandboxConfig.md) | How to run the file in the sandbox. Only accepted on dynamic-execution. | [optional] 
**Operation** | **string** |  | 

## Methods

### NewAnalyseEvidenceOperation

`func NewAnalyseEvidenceOperation(operation string, ) *AnalyseEvidenceOperation`

NewAnalyseEvidenceOperation instantiates a new AnalyseEvidenceOperation object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAnalyseEvidenceOperationWithDefaults

`func NewAnalyseEvidenceOperationWithDefaults() *AnalyseEvidenceOperation`

NewAnalyseEvidenceOperationWithDefaults instantiates a new AnalyseEvidenceOperation object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetConfig

`func (o *AnalyseEvidenceOperation) GetConfig() EvidenceSandboxConfig`

GetConfig returns the Config field if non-nil, zero value otherwise.

### GetConfigOk

`func (o *AnalyseEvidenceOperation) GetConfigOk() (*EvidenceSandboxConfig, bool)`

GetConfigOk returns a tuple with the Config field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConfig

`func (o *AnalyseEvidenceOperation) SetConfig(v EvidenceSandboxConfig)`

SetConfig sets Config field to given value.

### HasConfig

`func (o *AnalyseEvidenceOperation) HasConfig() bool`

HasConfig returns a boolean if a field has been set.

### GetOperation

`func (o *AnalyseEvidenceOperation) GetOperation() string`

GetOperation returns the Operation field if non-nil, zero value otherwise.

### GetOperationOk

`func (o *AnalyseEvidenceOperation) GetOperationOk() (*string, bool)`

GetOperationOk returns a tuple with the Operation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperation

`func (o *AnalyseEvidenceOperation) SetOperation(v string)`

SetOperation sets Operation field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


