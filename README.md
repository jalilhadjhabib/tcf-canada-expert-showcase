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

<p align="center"><img src="assets/screens/landing-desktop.webp" width="88%" alt="Public landing page"></p>
<p align="center"><img src="assets/screens/cand-dashboard-desktop.webp" width="88%" alt="Candidate dashboard"></p>
<p align="center">
  <img src="assets/screens/admin-corr-desktop.webp" width="49%" alt="AI pre-corrections with human override"> <img src="assets/screens/admin-dashboard-desktop.webp" width="49%" alt="Admin control center">
</p>
<p align="center">
  <img src="assets/screens/landing-mobile.webp" width="30%" alt="Landing page on mobile">
  <img src="assets/screens/cand-result-mobile.webp" width="30%" alt="Placement test result on mobile">
  <img src="assets/screens/calendar-mobile.webp" width="30%" alt="Session calendar on mobile">
</p>
<p align="center">
  <img src="assets/screens/cand-dashboard-mobile.webp" width="30%" alt="Candidate dashboard on mobile">
  <img src="assets/screens/cand-apps-mobile.webp" width="30%" alt="Pedagogical applications on mobile">
  <img src="assets/screens/admin-dashboard-mobile.webp" width="30%" alt="Admin dashboard on mobile">
</p>

<sub>Screenshots come from a local build with fictional demo data (invented candidates, example.com addresses, stored demo corrections).</sub>
