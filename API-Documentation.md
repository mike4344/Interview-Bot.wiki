# Interview Questions
***
* A logged in user can get a random interview question
> * GET `api/questions`

# Feedback 
* A logged in user can get feedback based on their answer to the interview question
> * GET `api/feedback/<feedback_id>` (Getting the feedback from the backend)
> * POST `api/feedback/<question_id>` (Sends back the answer information to be stored in the Feedback table)
> * DELETE `api/feedback/<feedback_id>` ( Deleting the feedback and the associated information)

# Video
* The video from the answer needs to be sent and stored
> * GET `api/video/<video_id>` (Grabs the link for the video)
> * POST `api/video/<question_id>` (Sends the video to the backend for storage using AWS)

