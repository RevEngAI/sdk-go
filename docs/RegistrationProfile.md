# RegistrationProfile

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CompanySize** | Pointer to **string** | Company size | [optional] 
**Country** | **string** | ISO 3166-1 alpha-2 country code | 
**CurrentTooling** | Pointer to **[]string** | Reverse engineering tools in use | [optional] 
**JobTitle** | **string** | Job title | 
**MarketingConsent** | **bool** | Whether the user opted in to product updates and news | 
**Organisation** | **string** | Organisation name, or Independent / not affiliated | 
**PrimaryUseCase** | **string** | Primary use case | 
**ReferralSource** | **string** | How the user heard about RevEng.AI | 
**Sector** | Pointer to **string** | Sector | [optional] 

## Methods

### NewRegistrationProfile

`func NewRegistrationProfile(country string, jobTitle string, marketingConsent bool, organisation string, primaryUseCase string, referralSource string, ) *RegistrationProfile`

NewRegistrationProfile instantiates a new RegistrationProfile object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRegistrationProfileWithDefaults

`func NewRegistrationProfileWithDefaults() *RegistrationProfile`

NewRegistrationProfileWithDefaults instantiates a new RegistrationProfile object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCompanySize

`func (o *RegistrationProfile) GetCompanySize() string`

GetCompanySize returns the CompanySize field if non-nil, zero value otherwise.

### GetCompanySizeOk

`func (o *RegistrationProfile) GetCompanySizeOk() (*string, bool)`

GetCompanySizeOk returns a tuple with the CompanySize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompanySize

`func (o *RegistrationProfile) SetCompanySize(v string)`

SetCompanySize sets CompanySize field to given value.

### HasCompanySize

`func (o *RegistrationProfile) HasCompanySize() bool`

HasCompanySize returns a boolean if a field has been set.

### GetCountry

`func (o *RegistrationProfile) GetCountry() string`

GetCountry returns the Country field if non-nil, zero value otherwise.

### GetCountryOk

`func (o *RegistrationProfile) GetCountryOk() (*string, bool)`

GetCountryOk returns a tuple with the Country field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCountry

`func (o *RegistrationProfile) SetCountry(v string)`

SetCountry sets Country field to given value.


### GetCurrentTooling

`func (o *RegistrationProfile) GetCurrentTooling() []string`

GetCurrentTooling returns the CurrentTooling field if non-nil, zero value otherwise.

### GetCurrentToolingOk

`func (o *RegistrationProfile) GetCurrentToolingOk() (*[]string, bool)`

GetCurrentToolingOk returns a tuple with the CurrentTooling field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentTooling

`func (o *RegistrationProfile) SetCurrentTooling(v []string)`

SetCurrentTooling sets CurrentTooling field to given value.

### HasCurrentTooling

`func (o *RegistrationProfile) HasCurrentTooling() bool`

HasCurrentTooling returns a boolean if a field has been set.

### SetCurrentToolingNil

`func (o *RegistrationProfile) SetCurrentToolingNil(b bool)`

 SetCurrentToolingNil sets the value for CurrentTooling to be an explicit nil

### UnsetCurrentTooling
`func (o *RegistrationProfile) UnsetCurrentTooling()`

UnsetCurrentTooling ensures that no value is present for CurrentTooling, not even an explicit nil
### GetJobTitle

`func (o *RegistrationProfile) GetJobTitle() string`

GetJobTitle returns the JobTitle field if non-nil, zero value otherwise.

### GetJobTitleOk

`func (o *RegistrationProfile) GetJobTitleOk() (*string, bool)`

GetJobTitleOk returns a tuple with the JobTitle field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJobTitle

`func (o *RegistrationProfile) SetJobTitle(v string)`

SetJobTitle sets JobTitle field to given value.


### GetMarketingConsent

`func (o *RegistrationProfile) GetMarketingConsent() bool`

GetMarketingConsent returns the MarketingConsent field if non-nil, zero value otherwise.

### GetMarketingConsentOk

`func (o *RegistrationProfile) GetMarketingConsentOk() (*bool, bool)`

GetMarketingConsentOk returns a tuple with the MarketingConsent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMarketingConsent

`func (o *RegistrationProfile) SetMarketingConsent(v bool)`

SetMarketingConsent sets MarketingConsent field to given value.


### GetOrganisation

`func (o *RegistrationProfile) GetOrganisation() string`

GetOrganisation returns the Organisation field if non-nil, zero value otherwise.

### GetOrganisationOk

`func (o *RegistrationProfile) GetOrganisationOk() (*string, bool)`

GetOrganisationOk returns a tuple with the Organisation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganisation

`func (o *RegistrationProfile) SetOrganisation(v string)`

SetOrganisation sets Organisation field to given value.


### GetPrimaryUseCase

`func (o *RegistrationProfile) GetPrimaryUseCase() string`

GetPrimaryUseCase returns the PrimaryUseCase field if non-nil, zero value otherwise.

### GetPrimaryUseCaseOk

`func (o *RegistrationProfile) GetPrimaryUseCaseOk() (*string, bool)`

GetPrimaryUseCaseOk returns a tuple with the PrimaryUseCase field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrimaryUseCase

`func (o *RegistrationProfile) SetPrimaryUseCase(v string)`

SetPrimaryUseCase sets PrimaryUseCase field to given value.


### GetReferralSource

`func (o *RegistrationProfile) GetReferralSource() string`

GetReferralSource returns the ReferralSource field if non-nil, zero value otherwise.

### GetReferralSourceOk

`func (o *RegistrationProfile) GetReferralSourceOk() (*string, bool)`

GetReferralSourceOk returns a tuple with the ReferralSource field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReferralSource

`func (o *RegistrationProfile) SetReferralSource(v string)`

SetReferralSource sets ReferralSource field to given value.


### GetSector

`func (o *RegistrationProfile) GetSector() string`

GetSector returns the Sector field if non-nil, zero value otherwise.

### GetSectorOk

`func (o *RegistrationProfile) GetSectorOk() (*string, bool)`

GetSectorOk returns a tuple with the Sector field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSector

`func (o *RegistrationProfile) SetSector(v string)`

SetSector sets Sector field to given value.

### HasSector

`func (o *RegistrationProfile) HasSector() bool`

HasSector returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


