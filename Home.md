Welcome to the CS690-FinalProject-FitnessTracker wiki!

# Scenario: A Day in the Life of Yusuf

**Morning**

Yusuf wakes up and looks in the mirror. “I need to get back into a fitness routine,” he thinks, tying his sneakers for a quick jog. Halfway through, he wonders, “How far did I run last time? Should I push for more today?”

He realizes hedidn’tlog his last workout and has no way of knowing ifhe’simproving.

**Late Morning**

At work, Yusuf’s friend Elena talks about her workout plan. “I do strength training on Mondays, yoga on Wednesdays, and cardio on Fridays,” she says. Yusuf nods, thinking that sounds great but admits, “I never know where to start when I hit the gym.”

**Lunch**

Over lunch, Yusuf scrolls through a fitness app and feels overwhelmed by the number of options. “I just need something simple to plan and track my workouts,” he mutters, closing the app without starting anything.

**Afternoon**

On the way home, Yusuf stops by asports store to buy new resistance bands. Standing in the aisle, he hesitates. “What exercises can I even do with these?”hewonders. He buys them anyway but knows he might forget to use them.

**Evening**

Back home, Yusuf flips through his notebook, looking for an old workout routine. He finds scribbled sets andrepsbut no dates or progress logs. “If I could just plan and track my workouts better, I’d stay consistent,” he sighs.


***

# Business Requirements
- I will create a console-based program that allows users to plan and track their workouts. Users will be able to log workouts with dates and results, such as time, distance, sets, and reps, so that they can track their workout progress and consistency. 

***


# Use Cases
* UC1: Add/remove an exercise to the workout library (Priority: High)
  * [FR1-1: User should be able to add an individual exercise to the workout library (UC-1)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/1)
    * Prioritization Rationale: This FR is high priority because individual workouts make up the building blocks for workout routines.
  * [FR1-2: User should be able to remove an individual exercise from the workout library (UC-1)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/10)


* UC2: Create/remove a workout routine (grouping individual exercises into a workout routine) (Priority: High)
  * [FR2-1: User should be able to group individual exercises from the workout library so they can create a workout routine (UC-2)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/11)
  * [FR2-2: User should be able to remove an existing workout routine (UC-2)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/12)

* UC3: Complete a routine (view/select & mark completed) (Priority: High)
  * [FR3-1: User should be able to view a list of created workout routines and select one (UC-3)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/13)
  * [FR3-2: User should be able to mark the selected workout routine as completed (UC-3)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/21) 

* UC4: Log a completed workout session
  * [FR4-1: On selecting a workout routine, a user should be able to log data about the workout session (UC-4)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/14)
  * [FR4-2: User should be able to add notes about a session (UC-4)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/22)

* UC5: View past workouts
  * [FR5-1: User should be able to view a past workout session (UC-5)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/15)
  * [FR5-2: User should be able to filter past workout sessions by type (UC-5)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/23)

* UC6: Track progress and consistency (Priority: High)
  * [FR6-1: User should be able to view stats about their workout routine (UC-6)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/16)
  * [FR6-2: User should be able to compare the two most recent activities by type to view progress (UC-6)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/24)
    * Prioritization Rationale: This FR is high priority because tracking progressing is one of the main purposes of this application.

# Non-Functional Requirements
  * [NFR1-1: The UI should be simple and easy to navigate](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/19)
  * [NFR2-1: The user should be able to log a workout session in less than 5 minutes]()