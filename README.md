# TCF Canada Expert

TCF Canada Expert gives candidates a structured way to prepare for the written and oral components of the TCF Canada exam.

[Open TCF Canada Expert](https://tcf-canada-expert.com/)

## What it does

- Presents training paths focused on writing and speaking.
- Offers an initial assessment and access to personalized preparation.
- Supports separate candidate and administration workflows.

## Stack and architecture

Laravel and PHP serve the application. Inertia connects server-side routes to a React frontend. Laravel organizes content, candidate services and administrative workflows into distinct application areas, with roles and policies governing access.

Role boundaries keep candidate-facing preparation separate from course and content administration while both use the same application.

## My role

I develop the platform across the public site, application interfaces and Laravel backend.

The public site shows the training formats and initial assessment entry point.

## Screenshots

<img src="assets/showcase/desktop.jpg" alt="Public TCF Canada preparation site on desktop" width="720">

<img src="assets/showcase/mobile.jpg" alt="Public assessment and training entry points at a mobile width" width="250">
