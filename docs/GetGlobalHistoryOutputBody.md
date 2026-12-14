# GetGlobalHistoryOutputBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Versions** | [**[]GlobalVariableVersion**](GlobalVariableVersion.md) | Every version of the global, newest first. The first element is the current value, so the list is never empty; a global that has never been edited has that one element only. | 

## Methods

### NewGetGlobalHistoryOutputBody

`func NewGetGlobalHistoryOutputBody(versions []GlobalVariableVersion, ) *GetGlobalHistoryOutputBody`

NewGetGlobalHistoryOutputBody instantiates a new GetGlobalHistoryOutputBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetGlobalHistoryOutputBodyWithDefaults

`func NewGetGlobalHistoryOutputBodyWithDefaults() *GetGlobalHistoryOutputBody`

NewGetGlobalHistoryOutputBodyWithDefaults instantiates a new GetGlobalHistoryOutputBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetVersions

`func (o *GetGlobalHistoryOutputBody) GetVersions() []GlobalVariableVersion`

GetVersions returns the Versions field if non-nil, zero value otherwise.

### GetVersionsOk

`func (o *GetGlobalHistoryOutputBody) GetVersionsOk() (*[]GlobalVariableVersion, bool)`

GetVersionsOk returns a tuple with the Versions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersions

`func (o *GetGlobalHistoryOutputBody) SetVersions(v []GlobalVariableVersion)`

SetVersions sets Versions field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


