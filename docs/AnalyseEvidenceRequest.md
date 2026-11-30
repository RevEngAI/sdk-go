# AnalyseEvidenceRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AnalysisScope** | Pointer to **string** | Visibility of the new analysis. Defaults to TEAM for an investigation shared with a team, and to PRIVATE otherwise. | [optional] 
**Operations** | [**[]AnalyseEvidenceOperation**](AnalyseEvidenceOperation.md) | Operations to run on the file. Leave out static-analysis to only run it in the sandbox. The server always adds an unpack attempt. Each operation&#39;s prerequisites must also be requested. | 

## Methods

### NewAnalyseEvidenceRequest

`func NewAnalyseEvidenceRequest(operations []AnalyseEvidenceOperation, ) *AnalyseEvidenceRequest`

NewAnalyseEvidenceRequest instantiates a new AnalyseEvidenceRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAnalyseEvidenceRequestWithDefaults

`func NewAnalyseEvidenceRequestWithDefaults() *AnalyseEvidenceRequest`

NewAnalyseEvidenceRequestWithDefaults instantiates a new AnalyseEvidenceRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAnalysisScope

`func (o *AnalyseEvidenceRequest) GetAnalysisScope() string`

GetAnalysisScope returns the AnalysisScope field if non-nil, zero value otherwise.

### GetAnalysisScopeOk

`func (o *AnalyseEvidenceRequest) GetAnalysisScopeOk() (*string, bool)`

GetAnalysisScopeOk returns a tuple with the AnalysisScope field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnalysisScope

`func (o *AnalyseEvidenceRequest) SetAnalysisScope(v string)`

SetAnalysisScope sets AnalysisScope field to given value.

### HasAnalysisScope

`func (o *AnalyseEvidenceRequest) HasAnalysisScope() bool`

HasAnalysisScope returns a boolean if a field has been set.

### GetOperations

`func (o *AnalyseEvidenceRequest) GetOperations() []AnalyseEvidenceOperation`

GetOperations returns the Operations field if non-nil, zero value otherwise.

### GetOperationsOk

`func (o *AnalyseEvidenceRequest) GetOperationsOk() (*[]AnalyseEvidenceOperation, bool)`

GetOperationsOk returns a tuple with the Operations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperations

`func (o *AnalyseEvidenceRequest) SetOperations(v []AnalyseEvidenceOperation)`

SetOperations sets Operations field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


