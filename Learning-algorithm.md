The purpose of `App\Services\LearningService` service is to find next exercise to present to a user when he uses the application [learning mode](https://github.com/rtrzebinski/simple-memorizer-3/wiki/Features#learning).

It detects what is the best exercise to present to a user based on several factors. Question is shown to the user and he is giving either good or bad answer. Verifying the answer depends on the client which has access to both question and answer. In current implementation these are just "good answer" and "bad answer" buttons making suitable call to the app.

When an answer to a given question is registered the following happens:

- number of good/bad answers is increased by one
- number of good/bad answers today is increased by one
- percent od good answers is updated

These results are stored in `exercise_results` pivot table that is connecting user with exercise.

Based on the above `App\Services\PointsCalculator` is calculating points per every exercise in lesson that is being learnt.

Points calculator is assigning each exercise a points value between 0 and 100. The more points the bigger chance for an exercise to be served next. 0 points meaning not possible to serve an exercise. 100 points exercise having 100 times bigger possibility to be served than 1 point exercise.




points calculation

hiding exercise after good answer

number of bad answers allowed per day