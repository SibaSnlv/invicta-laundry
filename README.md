# Invicta Residence Laundry Booking System

A real-time digital queue and booking dashboard built to eliminate physical wait times and enforce hardware accountability at Invicta.

## Project Overview

So, for years the laundry booking syystem was us having to go to the laundry room, book on a piece of paper and that was fine. However, it presented issues, if there's no paper, you can't book. You go to book hoping to find a slot. It was just inconvenient and a lot of effort. So, an idea came up about digitizing it. I eventually took on the project. In which, I had to figure out what the residents need from the system and everything.

Initiallly, the frontend was the simplest task. The interface of formatting the system and the look of it. The major challenge was the backend. Where would the bookings be stored, how will it be all accessed and seen. I evaluated using a local computer as the server, however that creates limitations as people would need to be at res to access the system and if the computer switches off the system is offline. After further research into cloud storage I tried out a couple platforms and Firebase was the best one.

After, integrating the two, I deployed it and used Netlify to host the web app. It worked in the first instance for the bare minimum of booking machines. However, I shared a Google Form for live feedback, and any suggestions. In that, I got feedback such as, the nature of the system logged people in under a random ID, meaning they can't revisit their booking to cancel or change it. Also, there were concerns for security and accessibility be that anyone could access it. The best resolution to both issues was introducing Google OAuth, to login more specifically with emails that are from the institution.

The project is scalable and has a wide spread number of applicable industries.

## Project Documentation
As a Business Analyst for this project, I gathered requirements, defined the scope, and worked out the system before writing the code. 
* [View Business Requirements Document (BRD)](./docs/BRD%20Invicta%20Laundry%20Booking%20System.pdf)
* [View Functional Requirements Document (FRD)](./docs/FRD%20Invicta%20Laundry%20Booking%20System.pdf)

## Technical Execution
* **Frontend:** HTML5, CSS3, Vanilla JavaScript, Vite
* **Backend:** Firebase Firestore (Real-time NoSQL Database)
* **Authentication:** Google OAuth 2.0
