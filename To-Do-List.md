welcome page: 
- the name is static (..Seth)
    - user model is not set since we have no data, so none of the user-related functions work

fields page:
- fields are set up in a way where if you need to add a new field, you have to make a new button as well as put a new image in assets
    - TODO: make it non-static? like an array of fields that you can use and then run ngFor on the page to make the field buttons (similar to how courses are being currently displayed)
        - idea: a fields model that contains the name and the image associated with it

courses page:
- the programs associated with the field are manually set in an array in the choices service: if adding more programs, it has to be changed in the choices service or it has to be set up in a new way that’s more dynamic
- images associated with the programs are not correct and are all the same currently because of how ngFor is set up
    - idea: add an img src field in program model so that a particular image can be set up in relation to the course
- credits are static, always displays 6 credits
    - the 10 course option is not implemented in any way in the current code, but i feel like it wouldn’t make sense for courses that 

course-info:
- dates are static because they’re not supposed to be there? so you can delete that code or reuse it in another place when we inevitably have to display the dates to the applicant for them to choose
    - idea: probably in another choice after they choose a city where they can pick a session and then show them potential dates? 
- when there are no other course options, the header “other course options” still shows. not sure if it should be there or not, but currently it’s still there :(
- “email me a brochure” button does not work
- the video in each course is the same and is also a dummy video
    - idea: add a video link to the course model so that it can be loaded based on the course
- alumni photo and testimonial is also dummy data: alumni service is not implemented and we didn’t have alumni data to put there

course-cities:
- image is same for all cities, refer to courses to see more details about this

course-city:
- photos and photo captions are dummy
- video is also dummy, refer to course-info for more details

finaid is fine

youroptions:
- the buttons on the page don’t do anything because we didn’t make the pages after this, so this is where we left off
