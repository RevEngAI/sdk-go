# SandboxRunUpdatedEvent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Actor** | [**EventActorBody**](EventActorBody.md) |  | 
**AnalysisId** | Pointer to **int64** | Analysis the event is about. | [optional] 
**CreatedAt** | **time.Time** |  | 
**Data** | [**SandboxRunUpdatedData**](SandboxRunUpdatedData.md) |  | 
**EvidenceId** | Pointer to **int64** | Evidence the event is about. | [optional] 
**Seq** | **int64** | Position in the investigation&#39;s event stream. | 
**TaskId** | Pointer to **string** | Task the event is about. | [optional] 
**Type** | **string** |  | 

## Methods

### NewSandboxRunUpdatedEvent

`func NewSandboxRunUpdatedEvent(actor EventActorBody, createdAt time.Time, data SandboxRunUpdatedData, seq int64, type_ string, ) *SandboxRunUpdatedEvent`

NewSandboxRunUpdatedEvent instantiates a new SandboxRunUpdatedEvent object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSandboxRunUpdatedEventWithDefaults

`func NewSandboxRunUpdatedEventWithDefaults() *SandboxRunUpdatedEvent`

NewSandboxRunUpdatedEventWithDefaults instantiates a new SandboxRunUpdatedEvent object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetActor

`func (o *SandboxRunUpdatedEvent) GetActor() EventActorBody`

GetActor returns the Actor field if non-nil, zero value otherwise.

### GetActorOk

`func (o *SandboxRunUpdatedEvent) GetActorOk() (*EventActorBody, bool)`

GetActorOk returns a tuple with the Actor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActor

`func (o *SandboxRunUpdatedEvent) SetActor(v EventActorBody)`

SetActor sets Actor field to given value.


### GetAnalysisId

`func (o *SandboxRunUpdatedEvent) GetAnalysisId() int64`

GetAnalysisId returns the AnalysisId field if non-nil, zero value otherwise.

### GetAnalysisIdOk

`func (o *SandboxRunUpdatedEvent) GetAnalysisIdOk() (*int64, bool)`

GetAnalysisIdOk returns a tuple with the AnalysisId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnalysisId

`func (o *SandboxRunUpdatedEvent) SetAnalysisId(v int64)`

SetAnalysisId sets AnalysisId field to given value.

### HasAnalysisId

`func (o *SandboxRunUpdatedEvent) HasAnalysisId() bool`

HasAnalysisId returns a boolean if a field has been set.

### GetCreatedAt

`func (o *SandboxRunUpdatedEvent) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *SandboxRunUpdatedEvent) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *SandboxRunUpdatedEvent) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetData

`func (o *SandboxRunUpdatedEvent) GetData() SandboxRunUpdatedData`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *SandboxRunUpdatedEvent) GetDataOk() (*SandboxRunUpdatedData, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *SandboxRunUpdatedEvent) SetData(v SandboxRunUpdatedData)`

SetData sets Data field to given value.


### GetEvidenceId

`func (o *SandboxRunUpdatedEvent) GetEvidenceId() int64`

GetEvidenceId returns the EvidenceId field if non-nil, zero value otherwise.

### GetEvidenceIdOk

`func (o *SandboxRunUpdatedEvent) GetEvidenceIdOk() (*int64, bool)`

GetEvidenceIdOk returns a tuple with the EvidenceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidenceId

`func (o *SandboxRunUpdatedEvent) SetEvidenceId(v int64)`

SetEvidenceId sets EvidenceId field to given value.

### HasEvidenceId

`func (o *SandboxRunUpdatedEvent) HasEvidenceId() bool`

HasEvidenceId returns a boolean if a field has been set.

### GetSeq

`func (o *SandboxRunUpdatedEvent) GetSeq() int64`

GetSeq returns the Seq field if non-nil, zero value otherwise.

### GetSeqOk

`func (o *SandboxRunUpdatedEvent) GetSeqOk() (*int64, bool)`

GetSeqOk returns a tuple with the Seq field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeq

`func (o *SandboxRunUpdatedEvent) SetSeq(v int64)`

SetSeq sets Seq field to given value.


### GetTaskId

`func (o *SandboxRunUpdatedEvent) GetTaskId() string`

GetTaskId returns the TaskId field if non-nil, zero value otherwise.

### GetTaskIdOk

`func (o *SandboxRunUpdatedEvent) GetTaskIdOk() (*string, bool)`

GetTaskIdOk returns a tuple with the TaskId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTaskId

`func (o *SandboxRunUpdatedEvent) SetTaskId(v string)`

SetTaskId sets TaskId field to given value.

### HasTaskId

`func (o *SandboxRunUpdatedEvent) HasTaskId() bool`

HasTaskId returns a boolean if a field has been set.

### GetType

`func (o *SandboxRunUpdatedEvent) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *SandboxRunUpdatedEvent) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *SandboxRunUpdatedEvent) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


