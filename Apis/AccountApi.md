# AccountApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**accountGet**](AccountApi#accountGet) | **GET** /Account | Get all accounts
[**accountIdDelete**](AccountApi#accountIdDelete) | **DELETE** /Account/{id} | Deletes account with specified id
[**accountIdGet**](AccountApi#accountIdGet) | **GET** /Account/{id} | Get account with specified id
[**accountIdPatch**](AccountApi#accountIdPatch) | **PATCH** /Account/{id} | Update account with specified id
[**accountIdScheduleGet**](AccountApi#accountIdScheduleGet) | **GET** /Account/{id}/schedule | Get schedule for account
[**accountPost**](AccountApi#accountPost) | **POST** /Account | Create new account


<a name="accountGet"></a>
# **accountGet**
> List accountGet()

Get all accounts

### Parameters
This endpoint does not need any parameter.

### Return type

[**List**](Account)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="accountIdDelete"></a>
# **accountIdDelete**
> accountIdDelete(id)

Deletes account with specified id

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]

### Return type

null (empty response body)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

<a name="accountIdGet"></a>
# **accountIdGet**
> Account accountIdGet(id)

Get account with specified id

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]

### Return type

[**Account**](Account)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="accountIdPatch"></a>
# **accountIdPatch**
> accountIdPatch(id, Account)

Update account with specified id

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]
 **Account** | [**Account**](Account)|  | [optional]

### Return type

null (empty response body)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: Not defined

<a name="accountIdScheduleGet"></a>
# **accountIdScheduleGet**
> List accountIdScheduleGet(id)

Get schedule for account

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]

### Return type

[**List**](Schedule)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="accountPost"></a>
# **accountPost**
> accountPost(Account)

Create new account

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **Account** | [**Account**](Account)|  | [optional]

### Return type

null (empty response body)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: Not defined

