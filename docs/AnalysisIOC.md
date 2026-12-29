# AnalysisIOC

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Description** | **string** | What the indicator means | 
**FunctionId** | **NullableInt64** | ID of the function it was found in. Null when the source does not resolve to one. | 
**FunctionName** | **NullableString** | Name of the function it was found in. Null when the source does not resolve to one. | 
**Id** | **int64** | ID of the indicator | 
**Source** | **NullableString** | Where in the binary it was found, usually a hex address. Null when none was recorded. | 
**SourceType** | **string** | Whether the report-analysis agent found the indicator or a user added it | 
**Type** | **string** | Indicator type | 
**Value** | **string** | The indicator itself | 

## Methods

### NewAnalysisIOC

`func NewAnalysisIOC(description string, functionId NullableInt64, functionName NullableString, id int64, source NullableString, sourceType string, type_ string, value string, ) *AnalysisIOC`

NewAnalysisIOC instantiates a new AnalysisIOC object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAnalysisIOCWithDefaults

`func NewAnalysisIOCWithDefaults() *AnalysisIOC`

NewAnalysisIOCWithDefaults instantiates a new AnalysisIOC object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDescription

`func (o *AnalysisIOC) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *AnalysisIOC) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *AnalysisIOC) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetFunctionId

`func (o *AnalysisIOC) GetFunctionId() int64`

GetFunctionId returns the FunctionId field if non-nil, zero value otherwise.

### GetFunctionIdOk

`func (o *AnalysisIOC) GetFunctionIdOk() (*int64, bool)`

GetFunctionIdOk returns a tuple with the FunctionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFunctionId

`func (o *AnalysisIOC) SetFunctionId(v int64)`

SetFunctionId sets FunctionId field to given value.


### SetFunctionIdNil

`func (o *AnalysisIOC) SetFunctionIdNil(b bool)`

 SetFunctionIdNil sets the value for FunctionId to be an explicit nil

### UnsetFunctionId
`func (o *AnalysisIOC) UnsetFunctionId()`

UnsetFunctionId ensures that no value is present for FunctionId, not even an explicit nil
### GetFunctionName

`func (o *AnalysisIOC) GetFunctionName() string`

GetFunctionName returns the FunctionName field if non-nil, zero value otherwise.

### GetFunctionNameOk

`func (o *AnalysisIOC) GetFunctionNameOk() (*string, bool)`

GetFunctionNameOk returns a tuple with the FunctionName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFunctionName

`func (o *AnalysisIOC) SetFunctionName(v string)`

SetFunctionName sets FunctionName field to given value.


### SetFunctionNameNil

`func (o *AnalysisIOC) SetFunctionNameNil(b bool)`

 SetFunctionNameNil sets the value for FunctionName to be an explicit nil

### UnsetFunctionName
`func (o *AnalysisIOC) UnsetFunctionName()`

UnsetFunctionName ensures that no value is present for FunctionName, not even an explicit nil
### GetId

`func (o *AnalysisIOC) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AnalysisIOC) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AnalysisIOC) SetId(v int64)`

SetId sets Id field to given value.


### GetSource

`func (o *AnalysisIOC) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *AnalysisIOC) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *AnalysisIOC) SetSource(v string)`

SetSource sets Source field to given value.


### SetSourceNil

`func (o *AnalysisIOC) SetSourceNil(b bool)`

 SetSourceNil sets the value for Source to be an explicit nil

### UnsetSource
`func (o *AnalysisIOC) UnsetSource()`

UnsetSource ensures that no value is present for Source, not even an explicit nil
### GetSourceType

`func (o *AnalysisIOC) GetSourceType() string`

GetSourceType returns the SourceType field if non-nil, zero value otherwise.

### GetSourceTypeOk

`func (o *AnalysisIOC) GetSourceTypeOk() (*string, bool)`

GetSourceTypeOk returns a tuple with the SourceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceType

`func (o *AnalysisIOC) SetSourceType(v string)`

SetSourceType sets SourceType field to given value.


### GetType

`func (o *AnalysisIOC) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *AnalysisIOC) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *AnalysisIOC) SetType(v string)`

SetType sets Type field to given value.


### GetValue

`func (o *AnalysisIOC) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *AnalysisIOC) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *AnalysisIOC) SetValue(v string)`

SetValue sets Value field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


