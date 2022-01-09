# AppointmentApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**appointmentGet**](AppointmentApi#appointmentGet) | **GET** /Appointment | Get all appointments
[**appointmentIdDelete**](AppointmentApi#appointmentIdDelete) | **DELETE** /Appointment/{id} | Delete appointment with specified id
[**appointmentIdPatch**](AppointmentApi#appointmentIdPatch) | **PATCH** /Appointment/{id} | Update appointment with specified id
[**appointmentPost**](AppointmentApi#appointmentPost) | **POST** /Appointment | Create a new appointment


<a name="appointmentGet"></a>
# **appointmentGet**
> List appointmentGet()

Get all appointments

### Parameters
This endpoint does not need any parameter.

### Return type

[**List**](Appointment)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="appointmentIdDelete"></a>
# **appointmentIdDelete**
> appointmentIdDelete(id)

Delete appointment with specified id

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

<a name="appointmentIdPatch"></a>
# **appointmentIdPatch**
> appointmentIdPatch(id, Appointment)

Update appointment with specified id

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]
 **Appointment** | [**Appointment**](Appointment)|  | [optional]

### Return type

null (empty response body)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: Not defined

<a name="appointmentPost"></a>
# **appointmentPost**
> Integer appointmentPost(Appointment)

Create a new appointment

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **Appointment** | [**Appointment**](Appointment)|  | [optional]

### Return type

**Integer**

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json

