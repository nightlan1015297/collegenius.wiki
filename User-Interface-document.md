# Content

We collect all UI related widget information here, all the Collegenius UI start from here.
The widget type in Collegenius can be simply categorized into several type.
You can find all UI related widget inside lib/ui folder :

* [Common widgets](https://github.com/nightlan1015297/collegenius/wiki/Common-widget)
* Views
* Pages

Common widgets are some small but powerful widget that Collegenius is widely use.
Views are some collection of widget that present data or information to the user.
Pages is a collection of Views which controls them and render them in correct occasion.
usually the widget that controlling Views. 

For example: widget [CourseSchedulePage] is a collection of : 
- Loading View
- CourseScheduleSuccessView
- CourseScheduleFailedView

When rendering CourseSchedulePage, Page will render the view by the status.
This status is manage by the business logic layer, in this case is CourseSchedulePageBloc.
