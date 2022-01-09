# CourseApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**courseGet**](CourseApi#courseGet) | **GET** /Course | Get all courses
[**courseIdAppointmentGet**](CourseApi#courseIdAppointmentGet) | **GET** /Course/{id}/appointment | Get all appointments of course
[**courseIdDelete**](CourseApi#courseIdDelete) | **DELETE** /Course/{id} | Delete course with specified id
[**courseIdPatch**](CourseApi#courseIdPatch) | **PATCH** /Course/{id} | Update course with specified id
[**courseIdRoadmapGet**](CourseApi#courseIdRoadmapGet) | **GET** /Course/{id}/roadmap | Get all roadmap items of course
[**courseIdScheduleGet**](CourseApi#courseIdScheduleGet) | **GET** /Course/{id}/schedule | Get all schedules of course
[**courseIdZoomGet**](CourseApi#courseIdZoomGet) | **GET** /Course/{id}/zoom | Get zoom link of course
[**coursePost**](CourseApi#coursePost) | **POST** /Course | Create a new course


<a name="courseGet"></a>
# **courseGet**
> List courseGet()

Get all courses

### Parameters
This endpoint does not need any parameter.

### Return type

[**List**](Course)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="courseIdAppointmentGet"></a>
# **courseIdAppointmentGet**
> List courseIdAppointmentGet(id)

Get all appointments of course

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]

### Return type

[**List**](Appointment)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="courseIdDelete"></a>
# **courseIdDelete**
> courseIdDelete(id)

Delete course with specified id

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

<a name="courseIdPatch"></a>
# **courseIdPatch**
> courseIdPatch(id, Course)

Update course with specified id

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]
 **Course** | [**Course**](Course)|  | [optional]

### Return type

null (empty response body)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: Not defined

<a name="courseIdRoadmapGet"></a>
# **courseIdRoadmapGet**
> List courseIdRoadmapGet(id)

Get all roadmap items of course

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]

### Return type

[**List**](RoadmapItem)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="courseIdScheduleGet"></a>
# **courseIdScheduleGet**
> List courseIdScheduleGet(id)

Get all schedules of course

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

<a name="courseIdZoomGet"></a>
# **courseIdZoomGet**
> Zoom courseIdZoomGet(id)

Get zoom link of course

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]

### Return type

[**Zoom**](Zoom)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="coursePost"></a>
# **coursePost**
> Integer coursePost(Course)

Create a new course

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **Course** | [**Course**](Course)|  | [optional]

### Return type

**Integer**

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json

