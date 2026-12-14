# ListLibrariesOutputBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Libraries** | [**[]Library**](Library.md) | Libraries of the requested binaries, sorted by name | 

## Methods

### NewListLibrariesOutputBody

`func NewListLibrariesOutputBody(libraries []Library, ) *ListLibrariesOutputBody`

NewListLibrariesOutputBody instantiates a new ListLibrariesOutputBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListLibrariesOutputBodyWithDefaults

`func NewListLibrariesOutputBodyWithDefaults() *ListLibrariesOutputBody`

NewListLibrariesOutputBodyWithDefaults instantiates a new ListLibrariesOutputBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLibraries

`func (o *ListLibrariesOutputBody) GetLibraries() []Library`

GetLibraries returns the Libraries field if non-nil, zero value otherwise.

### GetLibrariesOk

`func (o *ListLibrariesOutputBody) GetLibrariesOk() (*[]Library, bool)`

GetLibrariesOk returns a tuple with the Libraries field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLibraries

`func (o *ListLibrariesOutputBody) SetLibraries(v []Library)`

SetLibraries sets Libraries field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


