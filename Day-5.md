Friday. 

A quick, staccato morning standup today. Actions arising: 

- implement line breaks in posts - DONE
- research truncating postgres tables through Heroku, to mirror changes made to test DB to remove null values from post user_ids
- update user stories to cover photo and album features
- research image uploads and begin diagramming table interactions for photo and photo album features
- update wiki (ah)


Lunchtime update:

Having settled to use Rails own Active Storage to implement image uploads for photos, we found our version of rails (5.1.5) was not compatible. Time to  increment to version 5.2.0, making any fixes recommended by the warnings and checking our test suite passed each time. 