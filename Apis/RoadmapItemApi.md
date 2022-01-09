# RoadmapItemApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**roadmapItemGet**](RoadmapItemApi#roadmapItemGet) | **GET** /RoadmapItem | Get all roadmap items
[**roadmapItemIdDelete**](RoadmapItemApi#roadmapItemIdDelete) | **DELETE** /RoadmapItem/{id} | Delete roadmap item with specified id
[**roadmapItemIdPatch**](RoadmapItemApi#roadmapItemIdPatch) | **PATCH** /RoadmapItem/{id} | Update roadmap item with specified id
[**roadmapItemPost**](RoadmapItemApi#roadmapItemPost) | **POST** /RoadmapItem | Create a new roadmap item


<a name="roadmapItemGet"></a>
# **roadmapItemGet**
> List roadmapItemGet()

Get all roadmap items

### Parameters
This endpoint does not need any parameter.

### Return type

[**List**](RoadmapItem)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json, text/json

<a name="roadmapItemIdDelete"></a>
# **roadmapItemIdDelete**
> roadmapItemIdDelete(id)

Delete roadmap item with specified id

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

<a name="roadmapItemIdPatch"></a>
# **roadmapItemIdPatch**
> roadmapItemIdPatch(id, RoadmapItem)

Update roadmap item with specified id

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **Integer**|  | [default to null]
 **RoadmapItem** | [**RoadmapItem**](RoadmapItem)|  | [optional]

### Return type

null (empty response body)

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: Not defined

<a name="roadmapItemPost"></a>
# **roadmapItemPost**
> Integer roadmapItemPost(RoadmapItem)

Create a new roadmap item

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **RoadmapItem** | [**RoadmapItem**](RoadmapItem)|  | [optional]

### Return type

**Integer**

### Authorization

[basic](Home#basic)

### HTTP request headers

- **Content-Type**: application/json, text/json, application/*+json
- **Accept**: text/plain, application/json, text/json

