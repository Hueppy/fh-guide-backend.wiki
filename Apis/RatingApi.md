# RatingApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ratingGet**](RatingApi#ratingGet) | **GET** /Rating | Get all ratings
[**ratingIdDelete**](RatingApi#ratingIdDelete) | **DELETE** /Rating/{id} | Delete rating with specified id
[**ratingIdPatch**](RatingApi#ratingIdPatch) | **PATCH** /Rating/{id} | Update rating with specified id
[**ratingPost**](RatingApi#ratingPost) | **POST** /Rating | Create new rating


<a name="ratingGet"></a>
# **ratingGet**
> List ratingGet()

Get all ratings

### Parameters
This endpoint does not need any parameter.

### Return type

[**List**](Rating)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="ratingIdDelete"></a>
# **ratingIdDelete**
> ratingIdDelete(id)

Delete rating with specified id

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

<a name="ratingIdPatch"></a>
# **ratingIdPatch**
> ratingIdPatch(id, Rating)

Update rating with specified id

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]
 **Rating** | [**Rating**](Rating)|  | [optional]

### Return type

null (empty response body)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: Not defined

<a name="ratingPost"></a>
# **ratingPost**
> Integer ratingPost(Rating)

Create new rating

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **Rating** | [**Rating**](Rating)|  | [optional]

### Return type

**Integer**

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json

