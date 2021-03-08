### Learning service

The purpose of `App\Services\LearningService` service is to find next exercise to present to a user when he uses the application [learning mode](https://github.com/rtrzebinski/simple-memorizer-3/wiki/Features#learning).

It detects what is the best exercise to present to a user based on several factors:



storing user answers

points calculation

hiding exercise after good answer

number of bad answers allowed per day