# EvidenceRenamedEvent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Actor** | [**EventActorBody**](EventActorBody.md) |  | 
**AnalysisId** | Pointer to **int64** | Analysis the event is about. | [optional] 
**CreatedAt** | **time.Time** |  | 
**Data** | [**EvidenceRenamedData**](EvidenceRenamedData.md) |  | 
**EvidenceId** | Pointer to **int64** | Evidence the event is about. | [optional] 
**Seq** | **int64** | Position in the investigation&#39;s event stream. | 
**TaskId** | Pointer to **string** | Task the event is about. | [optional] 
**Type** | **string** |  | 

## Methods

### NewEvidenceRenamedEvent

`func NewEvidenceRenamedEvent(actor EventActorBody, createdAt time.Time, data EvidenceRenamedData, seq int64, type_ string, ) *EvidenceRenamedEvent`

NewEvidenceRenamedEvent instantiates a new EvidenceRenamedEvent object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEvidenceRenamedEventWithDefaults

`func NewEvidenceRenamedEventWithDefaults() *EvidenceRenamedEvent`

NewEvidenceRenamedEventWithDefaults instantiates a new EvidenceRenamedEvent object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetActor

`func (o *EvidenceRenamedEvent) GetActor() EventActorBody`

GetActor returns the Actor field if non-nil, zero value otherwise.

### GetActorOk

`func (o *EvidenceRenamedEvent) GetActorOk() (*EventActorBody, bool)`

GetActorOk returns a tuple with the Actor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActor

`func (o *EvidenceRenamedEvent) SetActor(v EventActorBody)`

SetActor sets Actor field to given value.


### GetAnalysisId

`func (o *EvidenceRenamedEvent) GetAnalysisId() int64`

GetAnalysisId returns the AnalysisId field if non-nil, zero value otherwise.

### GetAnalysisIdOk

`func (o *EvidenceRenamedEvent) GetAnalysisIdOk() (*int64, bool)`

GetAnalysisIdOk returns a tuple with the AnalysisId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnalysisId

`func (o *EvidenceRenamedEvent) SetAnalysisId(v int64)`

SetAnalysisId sets AnalysisId field to given value.

### HasAnalysisId

`func (o *EvidenceRenamedEvent) HasAnalysisId() bool`

HasAnalysisId returns a boolean if a field has been set.

### GetCreatedAt

`func (o *EvidenceRenamedEvent) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *EvidenceRenamedEvent) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *EvidenceRenamedEvent) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetData

`func (o *EvidenceRenamedEvent) GetData() EvidenceRenamedData`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *EvidenceRenamedEvent) GetDataOk() (*EvidenceRenamedData, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *EvidenceRenamedEvent) SetData(v EvidenceRenamedData)`

SetData sets Data field to given value.


### GetEvidenceId

`func (o *EvidenceRenamedEvent) GetEvidenceId() int64`

GetEvidenceId returns the EvidenceId field if non-nil, zero value otherwise.

### GetEvidenceIdOk

`func (o *EvidenceRenamedEvent) GetEvidenceIdOk() (*int64, bool)`

GetEvidenceIdOk returns a tuple with the EvidenceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidenceId

`func (o *EvidenceRenamedEvent) SetEvidenceId(v int64)`

SetEvidenceId sets EvidenceId field to given value.

### HasEvidenceId

`func (o *EvidenceRenamedEvent) HasEvidenceId() bool`

HasEvidenceId returns a boolean if a field has been set.

### GetSeq

`func (o *EvidenceRenamedEvent) GetSeq() int64`

GetSeq returns the Seq field if non-nil, zero value otherwise.

### GetSeqOk

`func (o *EvidenceRenamedEvent) GetSeqOk() (*int64, bool)`

GetSeqOk returns a tuple with the Seq field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeq

`func (o *EvidenceRenamedEvent) SetSeq(v int64)`

SetSeq sets Seq field to given value.


### GetTaskId

`func (o *EvidenceRenamedEvent) GetTaskId() string`

GetTaskId returns the TaskId field if non-nil, zero value otherwise.

### GetTaskIdOk

`func (o *EvidenceRenamedEvent) GetTaskIdOk() (*string, bool)`

GetTaskIdOk returns a tuple with the TaskId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTaskId

`func (o *EvidenceRenamedEvent) SetTaskId(v string)`

SetTaskId sets TaskId field to given value.

### HasTaskId

`func (o *EvidenceRenamedEvent) HasTaskId() bool`

HasTaskId returns a boolean if a field has been set.

### GetType

`func (o *EvidenceRenamedEvent) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *EvidenceRenamedEvent) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *EvidenceRenamedEvent) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


