# TutorPR – Final Project

## Repository Overview

This repository contains the source code (HTML, CSS, and JavaScript) for the **TutorPR** website.

### Purpose

TutorPR is a website designed to connect students with tutors, with a primary focus on Puerto Rico. It provides a simple way for students to find tutors, organize lessons, and schedule appointments.

**Project Status:** Semi-Functional

## Technologies Used

- HTML
- CSS
- JavaScript

## Installation and Use

1. Download the `TutorPR.zip` folder.
2. Extract the ZIP file to your computer.
3. Open the extracted folder.
4. Open `index.html` in your web browser to access the main home page.

## Website Structure

| File | Description |
|---|---|
| `index.html` | Home Page |
| `signup-student.html` | Student Sign-Up Screen |
| `signup-tutor.html` | Tutor Sign-Up Screen |
| `profile-student.html` | Student Profile |
| `profile-tutor.html` | Tutor Profile |
| `subject-tutors.html` | Subject-Specific Tutors |
| `booking.html` | Booking Options |
| `payment.html` | Payment Screen |
| `confirmed.html` | Booking Confirmation |
| `messages.html` | Messaging Screen |

## Page Descriptions

### 1. Home Page – `index.html`

- Includes a general header with a search bar, login, profile, and messages.
- Displays the main tutoring subjects and popular tutors.
- The TutorPR logo, located in the top-right corner, can be used to return to the home page.

### 2. Student Sign-Up – `signup-student.html`

- Registration form for students.
- Includes the following required fields:
  - Name
  - Email
  - Password
- Includes additional optional prompts.
- Users interested in becoming tutors can select **"Become a Tutor"**, which redirects them to the tutor registration screen.
- Users may also browse the website as guests.

### 3. Tutor Sign-Up – `signup-tutor.html`

- Registration form for tutors.
- Requests additional information, including:
  - Subjects taught
  - Experience level
  - Hourly rate

### 4. Student Profile – `profile-student.html`

- Displays the student's profile.
- Shows upcoming appointments.
- Includes an interactive cancel button for appointments.

### 5. Tutor Profile – `profile-tutor.html`

- Displays the tutor's profile.
- Shows subjects taught, new requests, and upcoming appointments.
- Includes an interactive cancel button for appointments.

### 6. Subject-Specific Tutors – `subject-tutors.html`

- Displays tutors who teach the subject selected from the home page.

### 7. Booking Options – `booking.html`

- Allows users to schedule tutoring appointments.
- Displays tutor information and available courses.
- Includes date and time selection.
- Allows users to configure the session format.

### 8. Payment Screen – `payment.html`

- Contains a form for entering payment information.

### 9. Booking Confirmation – `confirmed.html`

- Displays a visual confirmation after completing the booking process.

### 10. Messaging Screen – `messages.html`

- Provides an area where tutors and students can communicate.
- Intended to help with organization and scheduling.

## JavaScript Interactivity

The website includes the following JavaScript functionality:

### Sign-Up Screens

- Both student and tutor registration screens validate the Name, Email, and Password fields.
- If a required field is left empty, an alert notifies the user.
- Empty required fields are highlighted with a red border.

### Profile Screens

- Both student and tutor profiles include an interactive red **"X"** button.
- Clicking the button allows users to cancel an appointment.

## User Personas

- One primary user persona is included: **Carlos R.**, a mathematics tutor.
- Users can follow the booking process by:
  1. Selecting a tutor.
  2. Choosing a desired course.
  3. Scheduling a date and time.
  4. Selecting a session format.
- Other tutor personas currently redirect users to Carlos R.'s booking screen.

## Color System

The TutorPR website uses a simple color system to maintain a consistent visual identity.

| Color | Purpose | Hex Code |
|---|---|---|
| Dark Blue | Primary Color | `#1A368B` |
| Dark Blue Hover | Primary Hover | `#132869` |
| Soft Periwinkle | Secondary Color | `#D9E2FC` |
| Soft Periwinkle Hover | Secondary Hover | `#C4D3FA` |
| Red | Accent Color | `#D92B3A` |
| Light Gray | Page Background | `#F4F6FB` |
| White | Cards and Background | `#FFFFFF` |
| Dark Gray | Primary Text | `#111827` |
| Muted Gray | Secondary Text | `#4B5563` |

### CSS Color Variables

The following CSS variables are used throughout the website:

```css
:root {
    --primary-blue: #1A368B;
    --primary-blue-hover: #132869;
    --soft-periwinkle: #D9E2FC;
    --soft-periwinkle-hover: #C4D3FA;
    --accent-red: #D92B3A;
    --bg-page: #F4F6FB;
    --card-white: #FFFFFF;
    --text-dark: #111827;
    --text-muted: #4B5563;
}
```

## Additional Information

- **CSS:** Stylesheets are located in the `Style` folder.
- **JavaScript:** Scripts are located in the `Script` folder.
- **Images:** All website images are stored locally in the `images` folder.
- **Navigation:** The TutorPR logo, located in the top-right corner, can be used to navigate back to the home page.

