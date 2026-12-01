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

## Public site

<p align="center"><img src="assets/screens/landing-desktop.webp" width="88%" alt="Landing page on desktop"></p>
<p align="center">
  <img src="assets/screens/landing-formations-desktop.webp" width="49%" alt="Training formulas"> <img src="assets/screens/test-gratuit-desktop.webp" width="49%" alt="Placement test presentation">
</p>
<p align="center">
  <img src="assets/screens/landing-mobile.webp" width="30%" alt="Landing page on mobile">
  <img src="assets/screens/landing-3-mobile.webp" width="30%" alt="Formulas on mobile">
  <img src="assets/screens/login-mobile.webp" width="30%" alt="Login on mobile">
</p>

## Candidate area

<p align="center"><img src="assets/screens/cand-dashboard-desktop.webp" width="88%" alt="Candidate dashboard"></p>
<p align="center">
  <img src="assets/screens/cand-result-desktop.webp" width="49%" alt="Placement test result"> <img src="assets/screens/cand-result-2-desktop.webp" width="49%" alt="Correction per task">
</p>
<p align="center">
  <img src="assets/screens/cand-sessions-desktop.webp" width="49%" alt="Session calendar"> <img src="assets/screens/cand-contents-desktop.webp" width="49%" alt="Training contents">
</p>
<p align="center"><img src="assets/screens/cand-apps-desktop.webp" width="88%" alt="Pedagogical applications"></p>
<p align="center">
  <img src="assets/screens/cand-dashboard-mobile.webp" width="30%" alt="Dashboard on mobile">
  <img src="assets/screens/cand-result-mobile.webp" width="30%" alt="Result on mobile">
  <img src="assets/screens/cand-result-2-mobile.webp" width="30%" alt="Corrections on mobile">
  <img src="assets/screens/cand-contents-mobile.webp" width="30%" alt="Contents on mobile">
  <img src="assets/screens/cand-apps-mobile.webp" width="30%" alt="Applications on mobile">
</p>

## Admin area

<p align="center"><img src="assets/screens/admin-dashboard-desktop.webp" width="88%" alt="Admin control center"></p>
<p align="center">
  <img src="assets/screens/admin-corr-desktop.webp" width="49%" alt="AI pre-corrections with human override"> <img src="assets/screens/admin-candidate-desktop.webp" width="49%" alt="Candidate management">
</p>
<p align="center">
  <img src="assets/screens/admin-groups-desktop.webp" width="49%" alt="Groups and memberships"> <img src="assets/screens/admin-sessions-desktop.webp" width="49%" alt="Session planning">
</p>
<p align="center">
  <img src="assets/screens/admin-apps-desktop.webp" width="49%" alt="Pedagogical applications"> <img src="assets/screens/admin-settings-desktop.webp" width="49%" alt="Platform settings">
</p>
<p align="center">
  <img src="assets/screens/admin-dashboard-mobile.webp" width="30%" alt="Admin dashboard on mobile">
  <img src="assets/screens/admin-test-mobile.webp" width="30%" alt="Tests on mobile">
  <img src="assets/screens/admin-groups-mobile.webp" width="30%" alt="Groups on mobile">
  <img src="assets/screens/admin-sessions-mobile.webp" width="30%" alt="Sessions on mobile">
</p>

<sub>Screenshots come from a local build with fictional demo data (invented candidates, example.com addresses, stored demo corrections).</sub>
