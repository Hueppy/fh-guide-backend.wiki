# ScheduleApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**scheduleGet**](ScheduleApi#scheduleGet) | **GET** /Schedule | Get all schedules
[**scheduleIdDelete**](ScheduleApi#scheduleIdDelete) | **DELETE** /Schedule/{id} | Delete schedule with specified id
[**scheduleIdPatch**](ScheduleApi#scheduleIdPatch) | **PATCH** /Schedule/{id} | Update schedule with specified id
[**schedulePost**](ScheduleApi#schedulePost) | **POST** /Schedule | Create a new schedule


<a name="scheduleGet"></a>
# **scheduleGet**
> List scheduleGet()

Get all schedules

### Parameters
This endpoint does not need any parameter.

### Return type

[**List**](Schedule)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="scheduleIdDelete"></a>
# **scheduleIdDelete**
> scheduleIdDelete(id)

Delete schedule with specified id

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

<a name="scheduleIdPatch"></a>
# **scheduleIdPatch**
> scheduleIdPatch(id, Schedule)

Update schedule with specified id

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]
 **Schedule** | [**Schedule**](Schedule)|  | [optional]

### Return type

null (empty response body)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: Not defined

<a name="schedulePost"></a>
# **schedulePost**
> Integer schedulePost(Schedule)

Create a new schedule

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **Schedule** | [**Schedule**](Schedule)|  | [optional]

### Return type

**Integer**

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json

