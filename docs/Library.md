# Library

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BinaryIds** | **[]int64** | Every binary in the RevEng.AI library corpus of this library, matched or not | 
**CollectionId** | **NullableInt64** | Public collection of this library&#39;s corpus binaries, if one exists | 
**MatchedBinaryIds** | **[]int64** | Requested binaries of this library | 
**Name** | **string** | Library name, derived from the binary name | 

## Methods

### NewLibrary

`func NewLibrary(binaryIds []int64, collectionId NullableInt64, matchedBinaryIds []int64, name string, ) *Library`

NewLibrary instantiates a new Library object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLibraryWithDefaults

`func NewLibraryWithDefaults() *Library`

NewLibraryWithDefaults instantiates a new Library object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBinaryIds

`func (o *Library) GetBinaryIds() []int64`

GetBinaryIds returns the BinaryIds field if non-nil, zero value otherwise.

### GetBinaryIdsOk

`func (o *Library) GetBinaryIdsOk() (*[]int64, bool)`

GetBinaryIdsOk returns a tuple with the BinaryIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBinaryIds

`func (o *Library) SetBinaryIds(v []int64)`

SetBinaryIds sets BinaryIds field to given value.


### SetBinaryIdsNil

`func (o *Library) SetBinaryIdsNil(b bool)`

 SetBinaryIdsNil sets the value for BinaryIds to be an explicit nil

### UnsetBinaryIds
`func (o *Library) UnsetBinaryIds()`

UnsetBinaryIds ensures that no value is present for BinaryIds, not even an explicit nil
### GetCollectionId

`func (o *Library) GetCollectionId() int64`

GetCollectionId returns the CollectionId field if non-nil, zero value otherwise.

### GetCollectionIdOk

`func (o *Library) GetCollectionIdOk() (*int64, bool)`

GetCollectionIdOk returns a tuple with the CollectionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCollectionId

`func (o *Library) SetCollectionId(v int64)`

SetCollectionId sets CollectionId field to given value.


### SetCollectionIdNil

`func (o *Library) SetCollectionIdNil(b bool)`

 SetCollectionIdNil sets the value for CollectionId to be an explicit nil

### UnsetCollectionId
`func (o *Library) UnsetCollectionId()`

UnsetCollectionId ensures that no value is present for CollectionId, not even an explicit nil
### GetMatchedBinaryIds

`func (o *Library) GetMatchedBinaryIds() []int64`

GetMatchedBinaryIds returns the MatchedBinaryIds field if non-nil, zero value otherwise.

### GetMatchedBinaryIdsOk

`func (o *Library) GetMatchedBinaryIdsOk() (*[]int64, bool)`

GetMatchedBinaryIdsOk returns a tuple with the MatchedBinaryIds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatchedBinaryIds

`func (o *Library) SetMatchedBinaryIds(v []int64)`

SetMatchedBinaryIds sets MatchedBinaryIds field to given value.


### SetMatchedBinaryIdsNil

`func (o *Library) SetMatchedBinaryIdsNil(b bool)`

 SetMatchedBinaryIdsNil sets the value for MatchedBinaryIds to be an explicit nil

### UnsetMatchedBinaryIds
`func (o *Library) UnsetMatchedBinaryIds()`

UnsetMatchedBinaryIds ensures that no value is present for MatchedBinaryIds, not even an explicit nil
### GetName

`func (o *Library) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *Library) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *Library) SetName(v string)`

SetName sets Name field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


