### Learning service

The purpose of `App\Services\LearningService` service is to find next exercise to learn (present) for a user when he uses a [learning mode](https://github.com/rtrzebinski/simple-memorizer-3/wiki/Features#learning).

It detects what is the best exercise to present to a user based on several factors:



storing user answers

points calculation

hiding exercise after good answer

number of bad answers allowed per day