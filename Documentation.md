# User Documentation
A console-based application for planning and tracking workout routines.

## Running The Application
- You can follow the steps in the [Deployment guide](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/wiki/Documentation#deployment-documentation) to get the application up and running in your local environment.

## Usage
- After running `donet run` (or `dotnet FitnessTracker` if using the release version) in the project directory, you will be presented with the application's menu interface and able to interact with the application by selecting options from the menu. 


```
Welcome to the Fitness Tracker, No user selected!
1. Create User
2. Select User
3. Exercises Library
4. Workout Routines Library
5. Start Workout
6. View Workout History
7. View Progress and Stats
0. Exit
```


## Features
### 1. Creating / Selecting a User
** Create User **
- Enter a username
- The new user is automatically set as the current user.

** Select User **
- Displays a list of existing users.
- Enter the number next to the user to select them.

### 2. Exercise Library

Exercises are the building blocks of workout routines.

** Add Exercise **
1. Enter a name
2. Enter a description. This is used to capture info like sets, reps, or duration (e.g. 3 sets x 8 reps, 20 mins of Zone 3)
3. Select a type:
- 0 Cardio
- 1 Strength
- 2 Flexibility
- 3 Balance

** View Exercises **
- Displays all existing exercises in the library.

### 3. Workout Routines Library

Routines group workouts that can be completed as part of an exercise session.

** Create Workout Routine **
1. Enter a name.
2. List of existing exercises is shown.
3. Enter the numbers of the exercises you want to include, separated by commas (e.g. 1, 5, 8)

** View Workout Routines **
- Displays list of routines and their exercises. 

### 4. Starting a Workout

1. Select a routine from the list.
2. The exercises in the routine are displayed.
3. Enter `y` t mark the routine as completed.
4. Optionally enter the date/time of the workout, or leave blank to default to the current date/time.
5. The session is saved to your workout history.

### 5. Viewing Workout History

Displays all recorded workout sessions.


# Development Documentation
### Clone the repo
```
git clone https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker.git
cd CS690-FinalProject-FitnessTracker
```

### Build the project
```
cd CS690FinalProjectFitnessTracker/FitnessTracker
dotnet build
```

### Run the app
```
dotnet run
```






# Deployment Documentation

### Download the Release
1. Go to the [releases page](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/releases)
2. Download the latest release
3. Extract the zip
4. cd into the Releases/net10.0 directory
5. Run the executable using `dotnet FitnessTracker`


