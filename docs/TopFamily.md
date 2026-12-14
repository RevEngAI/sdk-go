# TopFamily

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CollectionId** | **NullableInt64** | Public collection of the family&#39;s corpus binaries, if one exists | 
**CollectionSize** | **NullableInt64** | Number of binaries in that collection | 
**DailyMatches** | **int64** | Analyses that matched the family in the last 24 hours | 
**Name** | **string** | Family name | 
**Rank** | **int64** | Position in the ranking, from 1 | 
**WeeklyMatches** | **int64** | Analyses that matched the family in the last 7 days | 
**WeeklyTrendPercent** | **NullableFloat64** | Change of weekly_matches against the 7 days before, in percent; null when those had none | 

## Methods

### NewTopFamily

`func NewTopFamily(collectionId NullableInt64, collectionSize NullableInt64, dailyMatches int64, name string, rank int64, weeklyMatches int64, weeklyTrendPercent NullableFloat64, ) *TopFamily`

NewTopFamily instantiates a new TopFamily object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewTopFamilyWithDefaults

`func NewTopFamilyWithDefaults() *TopFamily`

NewTopFamilyWithDefaults instantiates a new TopFamily object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCollectionId

`func (o *TopFamily) GetCollectionId() int64`

GetCollectionId returns the CollectionId field if non-nil, zero value otherwise.

### GetCollectionIdOk

`func (o *TopFamily) GetCollectionIdOk() (*int64, bool)`

GetCollectionIdOk returns a tuple with the CollectionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCollectionId

`func (o *TopFamily) SetCollectionId(v int64)`

SetCollectionId sets CollectionId field to given value.


### SetCollectionIdNil

`func (o *TopFamily) SetCollectionIdNil(b bool)`

 SetCollectionIdNil sets the value for CollectionId to be an explicit nil

### UnsetCollectionId
`func (o *TopFamily) UnsetCollectionId()`

UnsetCollectionId ensures that no value is present for CollectionId, not even an explicit nil
### GetCollectionSize

`func (o *TopFamily) GetCollectionSize() int64`

GetCollectionSize returns the CollectionSize field if non-nil, zero value otherwise.

### GetCollectionSizeOk

`func (o *TopFamily) GetCollectionSizeOk() (*int64, bool)`

GetCollectionSizeOk returns a tuple with the CollectionSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCollectionSize

`func (o *TopFamily) SetCollectionSize(v int64)`

SetCollectionSize sets CollectionSize field to given value.


### SetCollectionSizeNil

`func (o *TopFamily) SetCollectionSizeNil(b bool)`

 SetCollectionSizeNil sets the value for CollectionSize to be an explicit nil

### UnsetCollectionSize
`func (o *TopFamily) UnsetCollectionSize()`

UnsetCollectionSize ensures that no value is present for CollectionSize, not even an explicit nil
### GetDailyMatches

`func (o *TopFamily) GetDailyMatches() int64`

GetDailyMatches returns the DailyMatches field if non-nil, zero value otherwise.

### GetDailyMatchesOk

`func (o *TopFamily) GetDailyMatchesOk() (*int64, bool)`

GetDailyMatchesOk returns a tuple with the DailyMatches field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDailyMatches

`func (o *TopFamily) SetDailyMatches(v int64)`

SetDailyMatches sets DailyMatches field to given value.


### GetName

`func (o *TopFamily) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *TopFamily) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *TopFamily) SetName(v string)`

SetName sets Name field to given value.


### GetRank

`func (o *TopFamily) GetRank() int64`

GetRank returns the Rank field if non-nil, zero value otherwise.

### GetRankOk

`func (o *TopFamily) GetRankOk() (*int64, bool)`

GetRankOk returns a tuple with the Rank field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRank

`func (o *TopFamily) SetRank(v int64)`

SetRank sets Rank field to given value.


### GetWeeklyMatches

`func (o *TopFamily) GetWeeklyMatches() int64`

GetWeeklyMatches returns the WeeklyMatches field if non-nil, zero value otherwise.

### GetWeeklyMatchesOk

`func (o *TopFamily) GetWeeklyMatchesOk() (*int64, bool)`

GetWeeklyMatchesOk returns a tuple with the WeeklyMatches field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWeeklyMatches

`func (o *TopFamily) SetWeeklyMatches(v int64)`

SetWeeklyMatches sets WeeklyMatches field to given value.


### GetWeeklyTrendPercent

`func (o *TopFamily) GetWeeklyTrendPercent() float64`

GetWeeklyTrendPercent returns the WeeklyTrendPercent field if non-nil, zero value otherwise.

### GetWeeklyTrendPercentOk

`func (o *TopFamily) GetWeeklyTrendPercentOk() (*float64, bool)`

GetWeeklyTrendPercentOk returns a tuple with the WeeklyTrendPercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWeeklyTrendPercent

`func (o *TopFamily) SetWeeklyTrendPercent(v float64)`

SetWeeklyTrendPercent sets WeeklyTrendPercent field to given value.


### SetWeeklyTrendPercentNil

`func (o *TopFamily) SetWeeklyTrendPercentNil(b bool)`

 SetWeeklyTrendPercentNil sets the value for WeeklyTrendPercent to be an explicit nil

### UnsetWeeklyTrendPercent
`func (o *TopFamily) UnsetWeeklyTrendPercent()`

UnsetWeeklyTrendPercent ensures that no value is present for WeeklyTrendPercent, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


