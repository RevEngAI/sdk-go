# ExtractEvidenceInputBody

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Password** | Pointer to **string** | The archive&#39;s password, used only to open the archive and any archives inside it. When omitted, the archive is tried with no password and then with the password infected. | [optional] 

## Methods

### NewExtractEvidenceInputBody

`func NewExtractEvidenceInputBody() *ExtractEvidenceInputBody`

NewExtractEvidenceInputBody instantiates a new ExtractEvidenceInputBody object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewExtractEvidenceInputBodyWithDefaults

`func NewExtractEvidenceInputBodyWithDefaults() *ExtractEvidenceInputBody`

NewExtractEvidenceInputBodyWithDefaults instantiates a new ExtractEvidenceInputBody object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPassword

`func (o *ExtractEvidenceInputBody) GetPassword() string`

GetPassword returns the Password field if non-nil, zero value otherwise.

### GetPasswordOk

`func (o *ExtractEvidenceInputBody) GetPasswordOk() (*string, bool)`

GetPasswordOk returns a tuple with the Password field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPassword

`func (o *ExtractEvidenceInputBody) SetPassword(v string)`

SetPassword sets Password field to given value.

### HasPassword

`func (o *ExtractEvidenceInputBody) HasPassword() bool`

HasPassword returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


