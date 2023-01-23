## Groups
Users can: 
- **Get a list of all groups ('/groups'):** user can see a list of all the current groups, and click on a group to direct to that group's details
- **Get details of a single group ('/groups/:groupId'):** user sees a more detailed view with more information about that group, from here user can create an event for the group or delete it if they are the owner of the group
- **Create a group with an image ('/groups')**
- **Update a group ('/groups/:groupId'):** user can change the name, description, type, location, or image pertaining to the group
- **Delete a group ('/groups/:groupId')**

## Events
Users can: 
- **Get a list of all events ('/events'):** user can see a list of all the current events, and click on n event to direct to that event's details
- **Get details of a single event ('/events/:eventId'):** user sees a more detailed view with more information about that event, from here user can edit or delete the event if it belongs to a group they are the owner of
- **Create an event ('/groups/:groupId'):** users can create events for groups they are the owner of
- **Update an event ('/events/:eventId'):** user can change the venue, name, description, type, capacity, price, start date, or end date of the event
- **Delete an event ('/events/:eventId')**

## Note:
Updating or deleting a group/event is only possible if the user is the owner of that group/event. 