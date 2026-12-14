# ListEventsOutputBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Items** | [**[]InvestigationEventItem**](InvestigationEventItem.md) |  | 
**NextAfter** | Pointer to **int64** | Pass as after to fetch the next page. Absent on the last page. | [optional] 

## Methods

### NewListEventsOutputBody

`func NewListEventsOutputBody(items []InvestigationEventItem, ) *ListEventsOutputBody`

NewListEventsOutputBody instantiates a new ListEventsOutputBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewListEventsOutputBodyWithDefaults

`func NewListEventsOutputBodyWithDefaults() *ListEventsOutputBody`

NewListEventsOutputBodyWithDefaults instantiates a new ListEventsOutputBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetItems

`func (o *ListEventsOutputBody) GetItems() []InvestigationEventItem`

GetItems returns the Items field if non-nil, zero value otherwise.

### GetItemsOk

`func (o *ListEventsOutputBody) GetItemsOk() (*[]InvestigationEventItem, bool)`

GetItemsOk returns a tuple with the Items field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItems

`func (o *ListEventsOutputBody) SetItems(v []InvestigationEventItem)`

SetItems sets Items field to given value.


### GetNextAfter

`func (o *ListEventsOutputBody) GetNextAfter() int64`

GetNextAfter returns the NextAfter field if non-nil, zero value otherwise.

### GetNextAfterOk

`func (o *ListEventsOutputBody) GetNextAfterOk() (*int64, bool)`

GetNextAfterOk returns a tuple with the NextAfter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNextAfter

`func (o *ListEventsOutputBody) SetNextAfter(v int64)`

SetNextAfter sets NextAfter field to given value.

### HasNextAfter

`func (o *ListEventsOutputBody) HasNextAfter() bool`

HasNextAfter returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


