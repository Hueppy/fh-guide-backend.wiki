# Documentation for FHGuide.Api

<a name="documentation-for-api-endpoints"></a>
## Documentation for API Endpoints

All URIs are relative to *http://localhost*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AccountApi* | [**accountGet**](AccountApi#accountget) | **GET** /Account | Get all accounts
*AccountApi* | [**accountIdDelete**](AccountApi#accountiddelete) | **DELETE** /Account/{id} | Deletes account with specified id
*AccountApi* | [**accountIdGet**](AccountApi#accountidget) | **GET** /Account/{id} | Get account with specified id
*AccountApi* | [**accountIdPatch**](AccountApi#accountidpatch) | **PATCH** /Account/{id} | Update account with specified id
*AccountApi* | [**accountIdScheduleGet**](AccountApi#accountidscheduleget) | **GET** /Account/{id}/schedule | Get schedule for account
*AccountApi* | [**accountPost**](AccountApi#accountpost) | **POST** /Account | Create new account
*AppointmentApi* | [**appointmentGet**](AppointmentApi#appointmentget) | **GET** /Appointment | Get all appointments
*AppointmentApi* | [**appointmentIdDelete**](AppointmentApi#appointmentiddelete) | **DELETE** /Appointment/{id} | Delete appointment with specified id
*AppointmentApi* | [**appointmentIdPatch**](AppointmentApi#appointmentidpatch) | **PATCH** /Appointment/{id} | Update appointment with specified id
*AppointmentApi* | [**appointmentPost**](AppointmentApi#appointmentpost) | **POST** /Appointment | Create a new appointment
*CourseApi* | [**courseGet**](CourseApi#courseget) | **GET** /Course | Get all courses
*CourseApi* | [**courseIdAppointmentGet**](CourseApi#courseidappointmentget) | **GET** /Course/{id}/appointment | Get all appointments of course
*CourseApi* | [**courseIdDelete**](CourseApi#courseiddelete) | **DELETE** /Course/{id} | Delete course with specified id
*CourseApi* | [**courseIdPatch**](CourseApi#courseidpatch) | **PATCH** /Course/{id} | Update course with specified id
*CourseApi* | [**courseIdRoadmapGet**](CourseApi#courseidroadmapget) | **GET** /Course/{id}/roadmap | Get all roadmap items of course
*CourseApi* | [**courseIdScheduleGet**](CourseApi#courseidscheduleget) | **GET** /Course/{id}/schedule | Get all schedules of course
*CourseApi* | [**courseIdZoomGet**](CourseApi#courseidzoomget) | **GET** /Course/{id}/zoom | Get zoom link of course
*CourseApi* | [**coursePost**](CourseApi#coursepost) | **POST** /Course | Create a new course
*FaqApi* | [**faqGet**](FaqApi#faqget) | **GET** /Faq | Get all Faq
*FaqApi* | [**faqIdDelete**](FaqApi#faqiddelete) | **DELETE** /Faq/{id} | Delete question with specified id
*FaqApi* | [**faqIdPatch**](FaqApi#faqidpatch) | **PATCH** /Faq/{id} | Update question with specified id
*FaqApi* | [**faqPost**](FaqApi#faqpost) | **POST** /Faq | Add a question to Faq
*ModuleApi* | [**moduleGet**](ModuleApi#moduleget) | **GET** /Module | Get all modules
*ModuleApi* | [**moduleIdCourseGet**](ModuleApi#moduleidcourseget) | **GET** /Module/{id}/course | Get courses of module
*ModuleApi* | [**moduleIdDelete**](ModuleApi#moduleiddelete) | **DELETE** /Module/{id} | Delete module with specified id
*ModuleApi* | [**moduleIdFaqGet**](ModuleApi#moduleidfaqget) | **GET** /Module/{id}/faq | Get Faq of module
*ModuleApi* | [**moduleIdPatch**](ModuleApi#moduleidpatch) | **PATCH** /Module/{id} | Update module with specified id
*ModuleApi* | [**moduleIdRatingGet**](ModuleApi#moduleidratingget) | **GET** /Module/{id}/rating | Get ratings of module
*ModuleApi* | [**modulePost**](ModuleApi#modulepost) | **POST** /Module | Create a new module
*RatingApi* | [**ratingGet**](RatingApi#ratingget) | **GET** /Rating | Get all ratings
*RatingApi* | [**ratingIdDelete**](RatingApi#ratingiddelete) | **DELETE** /Rating/{id} | Delete rating with specified id
*RatingApi* | [**ratingIdPatch**](RatingApi#ratingidpatch) | **PATCH** /Rating/{id} | Update rating with specified id
*RatingApi* | [**ratingPost**](RatingApi#ratingpost) | **POST** /Rating | Create new rating
*RoadmapItemApi* | [**roadmapItemGet**](RoadmapItemApi#roadmapitemget) | **GET** /RoadmapItem | Get all roadmap items
*RoadmapItemApi* | [**roadmapItemIdDelete**](RoadmapItemApi#roadmapitemiddelete) | **DELETE** /RoadmapItem/{id} | Delete roadmap item with specified id
*RoadmapItemApi* | [**roadmapItemIdPatch**](RoadmapItemApi#roadmapitemidpatch) | **PATCH** /RoadmapItem/{id} | Update roadmap item with specified id
*RoadmapItemApi* | [**roadmapItemPost**](RoadmapItemApi#roadmapitempost) | **POST** /RoadmapItem | Create a new roadmap item
*ScheduleApi* | [**scheduleGet**](ScheduleApi#scheduleget) | **GET** /Schedule | Get all schedules
*ScheduleApi* | [**scheduleIdDelete**](ScheduleApi#scheduleiddelete) | **DELETE** /Schedule/{id} | Delete schedule with specified id
*ScheduleApi* | [**scheduleIdPatch**](ScheduleApi#scheduleidpatch) | **PATCH** /Schedule/{id} | Update schedule with specified id
*ScheduleApi* | [**schedulePost**](ScheduleApi#schedulepost) | **POST** /Schedule | Create a new schedule


<a name="documentation-for-models"></a>
## Documentation for Models

 - [Account](Account)
 - [Appointment](Appointment)
 - [Course](Course)
 - [Faq](Faq)
 - [Module](Module)
 - [Rating](Rating)
 - [RoadmapItem](RoadmapItem)
 - [Schedule](Schedule)
 - [Zoom](Zoom)


<a name="documentation-for-authorization"></a>
## Documentation for Authorization

<a name="basic"></a>
### basic

- **Type**: HTTP basic authentication

