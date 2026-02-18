Welcome to the CS690-FinalProject-FitnessTracker wiki!

# Scenario: A Day in the Life of Yusuf

**Morning**

Yusuf wakes up and looks in the mirror. “I need to get back into a fitness routine,” he thinks, tying his sneakers for a quick jog. Halfway through, he wonders, “How far did I run last time? Should I push for more today?”

He realizes he didn’t log his last workout and has no way of knowing if he’s improving.

**Late Morning**

At work, Yusuf’s friend Elena talks about her workout plan. “I do strength training on Mondays, yoga on Wednesdays, and cardio on Fridays,” she says. Yusuf nods, thinking that sounds great but admits, “I never know where to start when I hit the gym.”

**Lunch**

Over lunch, Yusuf scrolls through a fitness app and feels overwhelmed by the number of options. “I just need something simple to plan and track my workouts,” he mutters, closing the app without starting anything.

**Afternoon**

On the way home, Yusuf stops by a sports store to buy new resistance bands. Standing in the aisle, he hesitates. “What exercises can I even do with these?” he wonders. He buys them anyway but knows he might forget to use them.

**Evening**

Back home, Yusuf flips through his notebook, looking for an old workout routine. He finds scribbled sets and reps but no dates or progress logs. “If I could just plan and track my workouts better, I’d stay consistent,” he sighs.


***

# Business Requirements
- I will create a console-based program that allows users to plan and track their workouts. Users will be able to log workouts with dates and results, such as time, distance, sets, and reps, so that they can track their workout progress and consistency. 

***


# Use Cases
* UC1: Add/remove an exercise to the workout library (Priority: High)
    * Prioritization Rationale: This UC is high priority because exercises are the primary data point in this program.

  * [FR1-1: User should be able to add an individual exercise to the workout library (UC-1)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/1)
    * Prioritization Rationale: This FR is high priority because individual exercises make up the building blocks for workout routines.

  * [FR1-2: User should be able to remove an individual exercise from the workout library (UC-1)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/10)
    * Prioritization Rationale: This FR is a low priority because removing exercises isn't critical to completing the user's goal of logging/tracking workout routines 



* UC2: Create/remove a workout routine (grouping individual exercises into a workout routine) (Priority: High)
    * Prioritization Rationale: This UC is a high priority because routines are actionable plans for users.

  * [FR2-1: User should be able to group individual exercises from the workout library so they can create a workout routine (UC-2)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/11)
    * Prioritization Rationale: This FR is a high priority because routines are required before sessions can be logged.

  * [FR2-2: User should be able to remove an existing workout routine (UC-2)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/12)
    * Prioritization Rationale: This FR is a low priority because removing a routine isn't critical to achieving the users' goal.

* UC3: Complete a routine (view/select & mark completed) (Priority: High)
    * Prioritization Rationale: This UC is a high priority because completing routines allows workout logging and progress tracking.

  * [FR3-1: User should be able to view a list of created workout routines and select one (UC-3)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/13)
    * Prioritization Rationale: This FR is a high priority because users have to select a routine before marking it as completed.

  * [FR3-2: User should be able to mark the selected workout routine as completed (UC-3)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/21) 
    * Prioritization Rationale: This FR is a high priority because completion status is needed to begin the process of logging workout session data.

* UC4: Log a completed workout session (Priority: High)
    * Prioritization Rationale: This UC is a high priority because logging sessions is necessary for workout / progress tracking.

  * [FR4-1: On selecting a workout routine, a user should be able to log data about the workout session (UC-4)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/14)
    * Prioritization Rationale: This FR is a high priority because workout data is needed for progress tracking.

  * [FR4-2: User should be able to add notes about a session (UC-4)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/22)
    * Prioritization Rationale: This FR is a low priority because it isn't vital for achieving the users' goal.

* UC5: View past workouts (Priority: Medium)
    * Prioritization Rationale: This UC is a medium priority because  

  * [FR5-1: User should be able to view a past workout session (UC-5)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/15)

    * Prioritization Rationale: This FR is a medium priority because it allows a user to somewhat see their consistency.

  * [FR5-2: User should be able to filter past workout sessions by type (UC-5)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/23)
    * Prioritization Rationale: This FR is a low priority because it adds complexity and may prolong the development timeline.

* UC6: Track progress and consistency (Priority: High)
    * Prioritization Rationale: This UC is a high priority because tracking progress is one of the main goals of the program.

  * [FR6-1: User should be able to view stats about their workout routine (UC-6)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/16)
    * Prioritization Rationale: This FR is a high priority because viewing stats is one of the ways of tracking consistency.

  * [FR6-2: User should be able to compare the two most recent activities by type to view progress (UC-6)](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/24)
    * Prioritization Rationale: This FR is a high priority because comparing sessions is one of the ways of tracking progress.

# Non-Functional Requirements
  * [NFR1-1: The UI should be simple and easy to navigate](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/19)
      * Prioritization Rationale: This NFR is a high priority because the console-based UI relies on easy to navigate menus to navigate.

  * [NFR2-1: The user should be able to log a workout session in less than 5 minutes](https://github.com/mark-tutton/CS690-FinalProject-FitnessTracker/issues/20)
      * Prioritization Rationale: This NFR is a medium priority because the menus should be simple and quick to navigate. 
