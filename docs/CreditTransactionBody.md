# CreditTransactionBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AgentType** | **NullableString** | The agent an agent-run charge paid for, such as TRIAGE or SECRETS. Null for other kinds, and once the analysed binary has been purged | 
**Amount** | **NullableInt64** | Units charged or refunded (1000 units &#x3D; 1 credit). Null for a set | 
**AnalysisDeleted** | **bool** | True when the analysis the charge paid for has been deleted, whether or not it has been purged yet | 
**AnalysisId** | **NullableInt64** | Analysis the charge paid for. Null for user-level charges and sets | 
**AnalysisName** | **NullableString** | Name of the analysed binary. Still returned for a deleted analysis until it is purged; null when there is no analysis or it has been purged | 
**BalanceAfter** | **NullableInt64** | Units after a set. Null for charges and refunds | 
**BalanceBefore** | **NullableInt64** | Units before a set. Null for charges, refunds and a set with no earlier balance | 
**BalanceChange** | **NullableInt64** | balance_after minus balance_before. Null unless both are set | 
**Direction** | **string** | charge takes credits, refund gives a charge&#39;s credits back, set replaces the balance | 
**Kind** | **string** | What the entry was for. A refund has the kind of the charge it refunds | 
**OccurredAt** | **time.Time** | When the entry happened | 
**Refunded** | **bool** | True when the charge has been refunded | 
**RefundedAt** | **NullableTime** | When the charge was refunded. Null unless refunded | 
**TransactionId** | **int64** | Ledger entry ID. A refund carries the ID of the charge it refunds | 

## Methods

### NewCreditTransactionBody

`func NewCreditTransactionBody(agentType NullableString, amount NullableInt64, analysisDeleted bool, analysisId NullableInt64, analysisName NullableString, balanceAfter NullableInt64, balanceBefore NullableInt64, balanceChange NullableInt64, direction string, kind string, occurredAt time.Time, refunded bool, refundedAt NullableTime, transactionId int64, ) *CreditTransactionBody`

NewCreditTransactionBody instantiates a new CreditTransactionBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreditTransactionBodyWithDefaults

`func NewCreditTransactionBodyWithDefaults() *CreditTransactionBody`

NewCreditTransactionBodyWithDefaults instantiates a new CreditTransactionBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAgentType

`func (o *CreditTransactionBody) GetAgentType() string`

GetAgentType returns the AgentType field if non-nil, zero value otherwise.

### GetAgentTypeOk

`func (o *CreditTransactionBody) GetAgentTypeOk() (*string, bool)`

GetAgentTypeOk returns a tuple with the AgentType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentType

`func (o *CreditTransactionBody) SetAgentType(v string)`

SetAgentType sets AgentType field to given value.


### SetAgentTypeNil

`func (o *CreditTransactionBody) SetAgentTypeNil(b bool)`

 SetAgentTypeNil sets the value for AgentType to be an explicit nil

### UnsetAgentType
`func (o *CreditTransactionBody) UnsetAgentType()`

UnsetAgentType ensures that no value is present for AgentType, not even an explicit nil
### GetAmount

`func (o *CreditTransactionBody) GetAmount() int64`

GetAmount returns the Amount field if non-nil, zero value otherwise.

### GetAmountOk

`func (o *CreditTransactionBody) GetAmountOk() (*int64, bool)`

GetAmountOk returns a tuple with the Amount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAmount

`func (o *CreditTransactionBody) SetAmount(v int64)`

SetAmount sets Amount field to given value.


### SetAmountNil

`func (o *CreditTransactionBody) SetAmountNil(b bool)`

 SetAmountNil sets the value for Amount to be an explicit nil

### UnsetAmount
`func (o *CreditTransactionBody) UnsetAmount()`

UnsetAmount ensures that no value is present for Amount, not even an explicit nil
### GetAnalysisDeleted

`func (o *CreditTransactionBody) GetAnalysisDeleted() bool`

GetAnalysisDeleted returns the AnalysisDeleted field if non-nil, zero value otherwise.

### GetAnalysisDeletedOk

`func (o *CreditTransactionBody) GetAnalysisDeletedOk() (*bool, bool)`

GetAnalysisDeletedOk returns a tuple with the AnalysisDeleted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnalysisDeleted

`func (o *CreditTransactionBody) SetAnalysisDeleted(v bool)`

SetAnalysisDeleted sets AnalysisDeleted field to given value.


### GetAnalysisId

`func (o *CreditTransactionBody) GetAnalysisId() int64`

GetAnalysisId returns the AnalysisId field if non-nil, zero value otherwise.

### GetAnalysisIdOk

`func (o *CreditTransactionBody) GetAnalysisIdOk() (*int64, bool)`

GetAnalysisIdOk returns a tuple with the AnalysisId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnalysisId

`func (o *CreditTransactionBody) SetAnalysisId(v int64)`

SetAnalysisId sets AnalysisId field to given value.


### SetAnalysisIdNil

`func (o *CreditTransactionBody) SetAnalysisIdNil(b bool)`

 SetAnalysisIdNil sets the value for AnalysisId to be an explicit nil

### UnsetAnalysisId
`func (o *CreditTransactionBody) UnsetAnalysisId()`

UnsetAnalysisId ensures that no value is present for AnalysisId, not even an explicit nil
### GetAnalysisName

`func (o *CreditTransactionBody) GetAnalysisName() string`

GetAnalysisName returns the AnalysisName field if non-nil, zero value otherwise.

### GetAnalysisNameOk

`func (o *CreditTransactionBody) GetAnalysisNameOk() (*string, bool)`

GetAnalysisNameOk returns a tuple with the AnalysisName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAnalysisName

`func (o *CreditTransactionBody) SetAnalysisName(v string)`

SetAnalysisName sets AnalysisName field to given value.


### SetAnalysisNameNil

`func (o *CreditTransactionBody) SetAnalysisNameNil(b bool)`

 SetAnalysisNameNil sets the value for AnalysisName to be an explicit nil

### UnsetAnalysisName
`func (o *CreditTransactionBody) UnsetAnalysisName()`

UnsetAnalysisName ensures that no value is present for AnalysisName, not even an explicit nil
### GetBalanceAfter

`func (o *CreditTransactionBody) GetBalanceAfter() int64`

GetBalanceAfter returns the BalanceAfter field if non-nil, zero value otherwise.

### GetBalanceAfterOk

`func (o *CreditTransactionBody) GetBalanceAfterOk() (*int64, bool)`

GetBalanceAfterOk returns a tuple with the BalanceAfter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBalanceAfter

`func (o *CreditTransactionBody) SetBalanceAfter(v int64)`

SetBalanceAfter sets BalanceAfter field to given value.


### SetBalanceAfterNil

`func (o *CreditTransactionBody) SetBalanceAfterNil(b bool)`

 SetBalanceAfterNil sets the value for BalanceAfter to be an explicit nil

### UnsetBalanceAfter
`func (o *CreditTransactionBody) UnsetBalanceAfter()`

UnsetBalanceAfter ensures that no value is present for BalanceAfter, not even an explicit nil
### GetBalanceBefore

`func (o *CreditTransactionBody) GetBalanceBefore() int64`

GetBalanceBefore returns the BalanceBefore field if non-nil, zero value otherwise.

### GetBalanceBeforeOk

`func (o *CreditTransactionBody) GetBalanceBeforeOk() (*int64, bool)`

GetBalanceBeforeOk returns a tuple with the BalanceBefore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBalanceBefore

`func (o *CreditTransactionBody) SetBalanceBefore(v int64)`

SetBalanceBefore sets BalanceBefore field to given value.


### SetBalanceBeforeNil

`func (o *CreditTransactionBody) SetBalanceBeforeNil(b bool)`

 SetBalanceBeforeNil sets the value for BalanceBefore to be an explicit nil

### UnsetBalanceBefore
`func (o *CreditTransactionBody) UnsetBalanceBefore()`

UnsetBalanceBefore ensures that no value is present for BalanceBefore, not even an explicit nil
### GetBalanceChange

`func (o *CreditTransactionBody) GetBalanceChange() int64`

GetBalanceChange returns the BalanceChange field if non-nil, zero value otherwise.

### GetBalanceChangeOk

`func (o *CreditTransactionBody) GetBalanceChangeOk() (*int64, bool)`

GetBalanceChangeOk returns a tuple with the BalanceChange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBalanceChange

`func (o *CreditTransactionBody) SetBalanceChange(v int64)`

SetBalanceChange sets BalanceChange field to given value.


### SetBalanceChangeNil

`func (o *CreditTransactionBody) SetBalanceChangeNil(b bool)`

 SetBalanceChangeNil sets the value for BalanceChange to be an explicit nil

### UnsetBalanceChange
`func (o *CreditTransactionBody) UnsetBalanceChange()`

UnsetBalanceChange ensures that no value is present for BalanceChange, not even an explicit nil
### GetDirection

`func (o *CreditTransactionBody) GetDirection() string`

GetDirection returns the Direction field if non-nil, zero value otherwise.

### GetDirectionOk

`func (o *CreditTransactionBody) GetDirectionOk() (*string, bool)`

GetDirectionOk returns a tuple with the Direction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDirection

`func (o *CreditTransactionBody) SetDirection(v string)`

SetDirection sets Direction field to given value.


### GetKind

`func (o *CreditTransactionBody) GetKind() string`

GetKind returns the Kind field if non-nil, zero value otherwise.

### GetKindOk

`func (o *CreditTransactionBody) GetKindOk() (*string, bool)`

GetKindOk returns a tuple with the Kind field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKind

`func (o *CreditTransactionBody) SetKind(v string)`

SetKind sets Kind field to given value.


### GetOccurredAt

`func (o *CreditTransactionBody) GetOccurredAt() time.Time`

GetOccurredAt returns the OccurredAt field if non-nil, zero value otherwise.

### GetOccurredAtOk

`func (o *CreditTransactionBody) GetOccurredAtOk() (*time.Time, bool)`

GetOccurredAtOk returns a tuple with the OccurredAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOccurredAt

`func (o *CreditTransactionBody) SetOccurredAt(v time.Time)`

SetOccurredAt sets OccurredAt field to given value.


### GetRefunded

`func (o *CreditTransactionBody) GetRefunded() bool`

GetRefunded returns the Refunded field if non-nil, zero value otherwise.

### GetRefundedOk

`func (o *CreditTransactionBody) GetRefundedOk() (*bool, bool)`

GetRefundedOk returns a tuple with the Refunded field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefunded

`func (o *CreditTransactionBody) SetRefunded(v bool)`

SetRefunded sets Refunded field to given value.


### GetRefundedAt

`func (o *CreditTransactionBody) GetRefundedAt() time.Time`

GetRefundedAt returns the RefundedAt field if non-nil, zero value otherwise.

### GetRefundedAtOk

`func (o *CreditTransactionBody) GetRefundedAtOk() (*time.Time, bool)`

GetRefundedAtOk returns a tuple with the RefundedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefundedAt

`func (o *CreditTransactionBody) SetRefundedAt(v time.Time)`

SetRefundedAt sets RefundedAt field to given value.


### SetRefundedAtNil

`func (o *CreditTransactionBody) SetRefundedAtNil(b bool)`

 SetRefundedAtNil sets the value for RefundedAt to be an explicit nil

### UnsetRefundedAt
`func (o *CreditTransactionBody) UnsetRefundedAt()`

UnsetRefundedAt ensures that no value is present for RefundedAt, not even an explicit nil
### GetTransactionId

`func (o *CreditTransactionBody) GetTransactionId() int64`

GetTransactionId returns the TransactionId field if non-nil, zero value otherwise.

### GetTransactionIdOk

`func (o *CreditTransactionBody) GetTransactionIdOk() (*int64, bool)`

GetTransactionIdOk returns a tuple with the TransactionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTransactionId

`func (o *CreditTransactionBody) SetTransactionId(v int64)`

SetTransactionId sets TransactionId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


