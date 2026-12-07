# Laboratory Work 6

## Objective

Practice Android development with Kotlin and Jetpack Compose:

- building layouts with `Row`, `Column`, `Box`, and `Modifier`;
- using `dp`, `sp`, colors, and Material Theme;
- working with state, recomposition, `ViewModel`, and `StateFlow`;
- handling user actions through events or the Command pattern;
- splitting the interface into reusable composable components.

## General Requirements

Choose **one** application from the list and implement it using Kotlin and Jetpack Compose.

The project must include:

- several composable components;
- meaningful use of `Row`, `Column`, `Box`, and `Modifier`;
- a custom theme or customized Material Theme;
- a `ViewModel` for storing and managing state;
- `StateFlow` for passing state from the `ViewModel` to the UI;
- user action handling through events or commands;
- several screen states, such as empty, populated, error, or result;
- at least one `@Preview`;
- appropriate use of `dp` for dimensions and `sp` for text.

## Assignment Options

### 1. Habit Tracker

An application for tracking daily habits, such as drinking water, exercising, or reading.

**Features:**

- display a list of habits;
- add a new habit;
- delete a habit;
- mark a habit as completed;
- show progress: “Completed N out of M”;
- display an empty state when there are no habits;
- provide a button to reset daily completion marks.

### 2. Task Planner

A small To-Do List application for personal or study-related tasks.

**Features:**

- create a task with a title and priority;
- priorities: low, medium, high;
- mark a task as completed;
- filters: “All”, “Active”, and “Completed”;
- visually distinguish tasks by priority;
- show the number of active tasks;
- display an empty state for a list or selected filter.

### 3. Unit Converter

An application for converting measurement units.

**Features:**

- choose a category: temperature, length, or weight;
- enter an initial value;
- select source and target units;
- calculate and display the result;
- provide a button to swap units;
- handle invalid or empty input;
- create a separate composable component for the result card.

**Examples of conversions:**

- Celsius ↔ Fahrenheit;
- kilometers ↔ miles;
- kilograms ↔ pounds.

### 4. Quiz Application

An application with questions and multiple answer options.

**Features:**

- display a question and 3–4 answer options;
- allow the user to select one answer;
- move to the next question;
- count correct answers;
- show progress, for example: “Question 3 of 10”;
- display a final results screen;
- allow the user to restart the quiz.

Questions may be stored in a local Kotlin list.

### 5. Personal Expense Tracker

An application for tracking personal expenses.

**Features:**

- add an expense with a title, amount, and category;
- categories: food, transport, education, other;
- display a list of expenses;
- calculate the total amount spent;
- delete an expense;
- filter expenses by category;
- handle empty and invalid amount input.

### 6. Password Generator

An application that generates passwords based on selected settings.

**Features:**

- choose password length;
- switches for uppercase letters, numbers, and special characters;
- generate a random password;
- display the generated password;
- validate that at least one character type is selected;
- show a basic password-strength indicator;
- provide a button to clear or generate a new password.

### 7. Pomodoro Study Timer

An application for organizing study sessions and breaks.

**Features:**

- modes: “Study”, “Short Break”, and “Long Break”;
- display the remaining time;
- buttons: “Start”, “Pause”, and “Reset”;
- change the visual design depending on the selected mode;
- count completed study sessions;
- store timer state in a `ViewModel`.

A coroutine in the `ViewModel` may be used to decrease the timer value.

## Submission Requirements

The assignment must be submitted online.

Students must submit:

1. The complete Android Studio project as a `.zip` archive, or a link to a GitHub repository.
2. A report in **Microsoft Word (`.docx`)** or **Google Docs** format.
3. If using Google Docs, the sharing settings must allow the instructor to view the document.
4. The report must contain screenshots demonstrating that the application works.

## Report Structure

The report should include the following sections:

1. **Title Page**
    - course title;
    - laboratory work title;
    - student’s full name;
    - group;
    - instructor’s name;
    - submission date.

2. **Application Description**
    - selected assignment topic;
    - short description of the application;
    - main purpose of the application.

3. **Implemented Features**
    - list the implemented functions;
    - indicate any optional or additional features.

4. **Technology and Architecture**
    - Kotlin and Jetpack Compose;
    - `ViewModel`;
    - `StateFlow`;
    - events or Command pattern;
    - Material Theme;
    - other relevant technologies, if used.

5. **Application Structure**
    - briefly describe the main screens;
    - describe the main composable components;
    - explain where and how application state is stored.

6. **Screenshots**
    - include at least **4 screenshots** of the working application;
    - screenshots should demonstrate the main features;
    - include screenshots of special states where applicable: empty list, validation error, result screen, filter, completed task, etc.;
    - add short captions below each screenshot.

7. **Conclusion**
    - briefly describe what was implemented;
    - mention the main skills practiced during the work;
    - describe any difficulties encountered and how they were solved.

## Assessment Criteria

| Criterion | Points |
|---|---:|
| The application runs and its core logic works without critical errors | 2 |
| Correct use of Compose: components, `Row`, `Column`, `Box`, `Modifier`, spacing, and alignment | 2 |
| Neat interface, Material Theme, colors, `dp`, and `sp` | 2 |
| State is managed in a `ViewModel` using `StateFlow` | 3 |
| User actions are implemented through events or commands | 2 |
| Core functionality of the selected assignment is implemented | 2 |
| Special states are handled: empty list, input error, final screen, etc. | 1 |
| The application is split into composable components and includes at least one `@Preview` | 1 |
| **Total** | **15** |