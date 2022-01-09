# FaqApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**faqGet**](FaqApi#faqGet) | **GET** /Faq | Get all Faq
[**faqIdDelete**](FaqApi#faqIdDelete) | **DELETE** /Faq/{id} | Delete question with specified id
[**faqIdPatch**](FaqApi#faqIdPatch) | **PATCH** /Faq/{id} | Update question with specified id
[**faqPost**](FaqApi#faqPost) | **POST** /Faq | Add a question to Faq


<a name="faqGet"></a>
# **faqGet**
> List faqGet()

Get all Faq

### Parameters
This endpoint does not need any parameter.

### Return type

[**List**](Faq)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="faqIdDelete"></a>
# **faqIdDelete**
> faqIdDelete(id)

Delete question with specified id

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

<a name="faqIdPatch"></a>
# **faqIdPatch**
> faqIdPatch(id, Faq)

Update question with specified id

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]
 **Faq** | [**Faq**](Faq)|  | [optional]

### Return type

null (empty response body)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: Not defined

<a name="faqPost"></a>
# **faqPost**
> Integer faqPost(Faq)

Add a question to Faq

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **Faq** | [**Faq**](Faq)|  | [optional]

### Return type

**Integer**

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json

