# ModuleApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**moduleGet**](ModuleApi#moduleGet) | **GET** /Module | Get all modules
[**moduleIdCourseGet**](ModuleApi#moduleIdCourseGet) | **GET** /Module/{id}/course | Get courses of module
[**moduleIdDelete**](ModuleApi#moduleIdDelete) | **DELETE** /Module/{id} | Delete module with specified id
[**moduleIdFaqGet**](ModuleApi#moduleIdFaqGet) | **GET** /Module/{id}/faq | Get Faq of module
[**moduleIdPatch**](ModuleApi#moduleIdPatch) | **PATCH** /Module/{id} | Update module with specified id
[**moduleIdRatingGet**](ModuleApi#moduleIdRatingGet) | **GET** /Module/{id}/rating | Get ratings of module
[**modulePost**](ModuleApi#modulePost) | **POST** /Module | Create a new module


<a name="moduleGet"></a>
# **moduleGet**
> List moduleGet()

Get all modules

### Parameters
This endpoint does not need any parameter.

### Return type

[**List**](Module)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="moduleIdCourseGet"></a>
# **moduleIdCourseGet**
> List moduleIdCourseGet(id)

Get courses of module

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]

### Return type

[**List**](Course)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="moduleIdDelete"></a>
# **moduleIdDelete**
> moduleIdDelete(id)

Delete module with specified id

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

<a name="moduleIdFaqGet"></a>
# **moduleIdFaqGet**
> List moduleIdFaqGet(id)

Get Faq of module

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]

### Return type

[**List**](Faq)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="moduleIdPatch"></a>
# **moduleIdPatch**
> moduleIdPatch(id, Module)

Update module with specified id

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]
 **Module** | [**Module**](Module)|  | [optional]

### Return type

null (empty response body)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: Not defined

<a name="moduleIdRatingGet"></a>
# **moduleIdRatingGet**
> List moduleIdRatingGet(id)

Get ratings of module

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]

### Return type

[**List**](Rating)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="modulePost"></a>
# **modulePost**
> Integer modulePost(Module)

Create a new module

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **Module** | [**Module**](Module)|  | [optional]

### Return type

**Integer**

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json

