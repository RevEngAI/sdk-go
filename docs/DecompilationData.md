# DecompilationData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Decompilation** | Pointer to **string** | Source code with placeholders replaced | [optional] 
**Source** | Pointer to **string** | What produced the decompilation: model, the decompiler model alone; model_repaired_by_llm, the model&#39;s output repaired by an LLM; llm_fallback and llm_repaired, an LLM in the model&#39;s place. Absent until a run has succeeded. | [optional] 
**Status** | **string** | Task status | 
**Truncation** | Pointer to [**TraceTruncationResult**](TraceTruncationResult.md) | Set when the function was longer than the decompiler can read, so the decompilation covers only its first part. Absent when the decompiler saw the whole function, until a run has succeeded, and for runs that predate the check. | [optional] 

## Methods

### NewDecompilationData

`func NewDecompilationData(status string, ) *DecompilationData`

NewDecompilationData instantiates a new DecompilationData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDecompilationDataWithDefaults

`func NewDecompilationDataWithDefaults() *DecompilationData`

NewDecompilationDataWithDefaults instantiates a new DecompilationData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDecompilation

`func (o *DecompilationData) GetDecompilation() string`

GetDecompilation returns the Decompilation field if non-nil, zero value otherwise.

### GetDecompilationOk

`func (o *DecompilationData) GetDecompilationOk() (*string, bool)`

GetDecompilationOk returns a tuple with the Decompilation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDecompilation

`func (o *DecompilationData) SetDecompilation(v string)`

SetDecompilation sets Decompilation field to given value.

### HasDecompilation

`func (o *DecompilationData) HasDecompilation() bool`

HasDecompilation returns a boolean if a field has been set.

### GetSource

`func (o *DecompilationData) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *DecompilationData) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *DecompilationData) SetSource(v string)`

SetSource sets Source field to given value.

### HasSource

`func (o *DecompilationData) HasSource() bool`

HasSource returns a boolean if a field has been set.

### GetStatus

`func (o *DecompilationData) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *DecompilationData) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *DecompilationData) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetTruncation

`func (o *DecompilationData) GetTruncation() TraceTruncationResult`

GetTruncation returns the Truncation field if non-nil, zero value otherwise.

### GetTruncationOk

`func (o *DecompilationData) GetTruncationOk() (*TraceTruncationResult, bool)`

GetTruncationOk returns a tuple with the Truncation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTruncation

`func (o *DecompilationData) SetTruncation(v TraceTruncationResult)`

SetTruncation sets Truncation field to given value.

### HasTruncation

`func (o *DecompilationData) HasTruncation() bool`

HasTruncation returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


