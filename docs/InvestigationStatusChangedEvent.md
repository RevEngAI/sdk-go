# InvestigationStatusChangedEvent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Actor** | [**EventActorBody**](EventActorBody.md) |  | 
**AnalysisId** | Pointer to **int64** | Analysis the event is about. | [optional] 
**CreatedAt** | **time.Time** |  | 
**Data** | [**InvestigationStatusChangedData**](InvestigationStatusChangedData.md) |  | 
**EvidenceId** | Pointer to **int64** | Evidence the event is about. | [optional] 
**Seq** | **int64** | Position in the investigation&#39;s event stream. | 
**TaskId** | Pointer to **string** | Task the event is about. | [optional] 
**Type** | **string** |  | 

## Methods

### NewInvestigationStatusChangedEvent

`func NewInvestigationStatusChangedEvent(actor EventActorBody, createdAt time.Time, data InvestigationStatusChangedData, seq int64, type_ string, ) *InvestigationStatusChangedEvent`

NewInvestigationStatusChangedEvent instantiates a new InvestigationStatusChangedEvent object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewInvestigationStatusChangedEventWithDefaults

`func NewInvestigationStatusChangedEventWithDefaults() *InvestigationStatusChangedEvent`

NewInvestigationStatusChangedEventWithDefaults instantiates a new InvestigationStatusChangedEvent object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetActor

`func (o *InvestigationStatusChangedEvent) GetActor() EventActorBody`

GetActor returns the Actor field if non-nil, zero value otherwise.

### GetActorOk

`func (o *InvestigationStatusChangedEvent) GetActorOk() (*EventActorBody, bool)`

GetActorOk returns a tuple with the Actor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActor

`func (o *InvestigationStatusChangedEvent) SetActor(v EventActorBody)`

SetActor sets Actor field to given value.


### GetAnalysisId

`func (o *InvestigationStatusChangedEvent) GetAnalysisId() int64`

GetAnalysisId returns the AnalysisId field if non-nil, zero value otherwise.

### GetAnalysisIdOk

`func (o *InvestigationStatusChangedEvent) GetAnalysisIdOk() (*int64, bool)`

GetAnalysisIdOk returns a tuple with the AnalysisId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnalysisId

`func (o *InvestigationStatusChangedEvent) SetAnalysisId(v int64)`

SetAnalysisId sets AnalysisId field to given value.

### HasAnalysisId

`func (o *InvestigationStatusChangedEvent) HasAnalysisId() bool`

HasAnalysisId returns a boolean if a field has been set.

### GetCreatedAt

`func (o *InvestigationStatusChangedEvent) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *InvestigationStatusChangedEvent) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *InvestigationStatusChangedEvent) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetData

`func (o *InvestigationStatusChangedEvent) GetData() InvestigationStatusChangedData`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *InvestigationStatusChangedEvent) GetDataOk() (*InvestigationStatusChangedData, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *InvestigationStatusChangedEvent) SetData(v InvestigationStatusChangedData)`

SetData sets Data field to given value.


### GetEvidenceId

`func (o *InvestigationStatusChangedEvent) GetEvidenceId() int64`

GetEvidenceId returns the EvidenceId field if non-nil, zero value otherwise.

### GetEvidenceIdOk

`func (o *InvestigationStatusChangedEvent) GetEvidenceIdOk() (*int64, bool)`

GetEvidenceIdOk returns a tuple with the EvidenceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEvidenceId

`func (o *InvestigationStatusChangedEvent) SetEvidenceId(v int64)`

SetEvidenceId sets EvidenceId field to given value.

### HasEvidenceId

`func (o *InvestigationStatusChangedEvent) HasEvidenceId() bool`

HasEvidenceId returns a boolean if a field has been set.

### GetSeq

`func (o *InvestigationStatusChangedEvent) GetSeq() int64`

GetSeq returns the Seq field if non-nil, zero value otherwise.

### GetSeqOk

`func (o *InvestigationStatusChangedEvent) GetSeqOk() (*int64, bool)`

GetSeqOk returns a tuple with the Seq field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSeq

`func (o *InvestigationStatusChangedEvent) SetSeq(v int64)`

SetSeq sets Seq field to given value.


### GetTaskId

`func (o *InvestigationStatusChangedEvent) GetTaskId() string`

GetTaskId returns the TaskId field if non-nil, zero value otherwise.

### GetTaskIdOk

`func (o *InvestigationStatusChangedEvent) GetTaskIdOk() (*string, bool)`

GetTaskIdOk returns a tuple with the TaskId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTaskId

`func (o *InvestigationStatusChangedEvent) SetTaskId(v string)`

SetTaskId sets TaskId field to given value.

### HasTaskId

`func (o *InvestigationStatusChangedEvent) HasTaskId() bool`

HasTaskId returns a boolean if a field has been set.

### GetType

`func (o *InvestigationStatusChangedEvent) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *InvestigationStatusChangedEvent) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *InvestigationStatusChangedEvent) SetType(v string)`

SetType sets Type field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


