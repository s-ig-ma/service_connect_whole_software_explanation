# service_connect_whole_software_explanation
# Zaria ServiceConnect

Zaria ServiceConnect is a service marketplace for Zaria residents. It helps a resident find a trusted service provider, such as an electrician, plumber, cleaner, technician, or another skilled worker, and book that person for a job.

This README is written for project defense preparation. It explains the system in simple English, including how the parts connect and how to answer common lecturer questions.

## 1. System Overview

### What This Software Is

Zaria ServiceConnect is an online platform that connects three groups of people:

- Residents: people who need a service.
- Providers: skilled workers who offer services.
- Admin: the person who controls and monitors the platform.

The system has five main parts:

- FastAPI backend: the main brain of the system.
- SQLite database: where the system stores information.
- React web application: browser app for residents and providers.
- React admin dashboard: browser app for admin users.
- Kotlin Android application: mobile app for residents and providers.

### What Problem It Solves

In many communities, residents may not know where to find reliable workers. They may also have no easy way to compare providers, book a job, track the job, or report a problem.

Zaria ServiceConnect solves this by giving residents one place to:

- Search for available providers.
- See provider details.
- Book a provider.
- Track booking progress.
- Submit complaints when something goes wrong.

It also helps providers receive bookings and helps admin approve providers and handle disputes.

### Who Uses It

Residents use the web app or Android app to find providers and book services.

Providers use the web app or Android app to register, manage their profile, accept or decline bookings, update availability, and respond to complaint messages.

Admin uses the admin dashboard to approve providers, view users, monitor bookings, resolve complaints, suspend providers, or deactivate accounts.

### High-Level Workflow

1. A resident registers by entering basic details like name, email, phone, password, location, and home address.
2. A provider registers by entering their details, service information, experience, location, and verification documents.
3. Admin reviews the provider and approves them before residents can book them.
4. A resident searches for a service, such as "electrician".
5. The frontend sends that search request to the backend.
6. The backend checks the database and returns matching approved providers.
7. The resident selects a provider and creates a booking.
8. The backend saves the booking and notifies the provider.
9. The provider accepts, declines, or later requests job completion.
10. The resident confirms completion when satisfied.
11. If there is a problem, the resident submits a complaint.
12. Admin reviews the complaint, sends messages, updates the status, and may record actions like warnings or suspension.

### How All Parts Connect

The Android app, web app, and admin dashboard do not store the main data themselves. They send requests to the backend.

The backend receives those requests, checks the rules, reads or writes data in SQLite, and sends a response back.

Example:

```text
Resident clicks "Book Provider"
        |
        v
Web app or Android app sends booking details to backend
        |
        v
Backend checks if the provider exists and can be booked
        |
        v
Backend saves the booking in SQLite
        |
        v
Backend returns the new booking to the app
```

## 2. Backend README

The backend README is here: [zaria-serviceconnect-backend/backend/README.md](zaria-serviceconnect-backend/backend/README.md)

Short explanation:

The backend is the central part of the system. It is built with FastAPI, which is a Python tool for building APIs. An API is a set of doors that other apps can use to talk to the backend.

The backend handles:

- Login and registration.
- User roles.
- Provider approval.
- Provider search.
- Bookings.
- Complaints.
- Messages.
- Notifications.
- Database storage.

## 3. Web App README

The web app README is here: [web-app/README.md](web-app/README.md)

Short explanation:

The web app is the browser interface for residents and providers. Residents use it to search and book. Providers use it to manage requests and availability.

## 4. Admin Dashboard README

The admin dashboard README is here: [admin-dashboard/README.md](admin-dashboard/README.md)

Short explanation:

The admin dashboard is the control panel. Admin users use it to approve providers, view users, check bookings, and manage complaints.

## 5. Android App README

The Android app README is here: [ZariaServiceConnect-kotlin/ZariaServiceConnect/README.md](ZariaServiceConnect-kotlin/ZariaServiceConnect/README.md)

Short explanation:

The Android app gives residents and providers mobile access to the same backend system. It uses Retrofit, which is a Kotlin library that helps Android apps send API requests.

## 6. Feature Explanations

### Complaint System

What it does:

The complaint system allows a resident to report a problem about a booking.

How it works internally:

- A complaint must be connected to a real booking.
- The backend checks that the booking belongs to the resident.
- The backend saves the complaint in the `complaints` table.
- Admin can update the complaint status: `open`, `in_review`, or `resolved`.
- Admin can send complaint messages to the resident or provider.
- Admin can record actions such as warning, suspension, or account deactivation.

Frontend and backend interaction:

- Resident clicks complaint button.
- Frontend sends `booking_id` and complaint message to `POST /complaints/`.
- Backend saves it and returns the complaint.
- Admin dashboard loads complaints using `GET /complaints/`.

### Search System

What it does:

The search system helps residents find providers by name, category, custom service name, description, or location.

How it works internally:

- The resident types a search word.
- The frontend sends the word to `/providers/search`.
- The backend checks approved providers only.
- It compares the search word with provider name, category, custom service name, description, and location.
- If the app sends the resident's latitude and longitude, the backend calculates distance and sorts nearer providers first.

Location-based search:

The backend uses latitude and longitude. Latitude and longitude are numbers that describe a place on a map. The backend calculates the distance between the resident and each provider.

### Booking System

What it does:

The booking system allows a resident to request a provider for a job.

How it works internally:

- A booking stores the resident, provider, service description, date, time, address, notes, and status.
- New bookings start as `pending`.
- Provider can change status to `accepted` or `declined`.
- If accepted, the provider becomes `busy`.
- Provider can request completion.
- Resident confirms completion.
- When completed, the provider can become available again if there are no other open jobs.

### Availability System

What it does:

The availability system shows whether a provider can currently take work.

Statuses:

- `available`: provider can accept bookings.
- `busy`: provider has active work.
- `offline`: provider does not want new bookings now.

How it works internally:

- Provider can manually set availability.
- Backend also changes availability automatically when bookings are accepted or completed.
- Residents cannot book a provider who is offline.

### Flexible Service System

What it does:

Providers can either choose a predefined category or enter their own custom service name.

Why it matters:

This makes the system flexible. If a provider offers a service that is not already in the category list, they can still register.

How it works internally:

- Provider registration accepts either `category_id` or `service_name`.
- Backend rejects provider registration if both are missing.
- Search checks both category name and custom service name.

### Notification System

What it does:

The notification system gives users updates about important events.

How it works internally:

- Backend creates notification records when bookings, complaints, messages, or admin actions happen.
- Users can view their notifications.
- Android also supports device token registration for push notifications.

Current note:

The system has database notifications and Android device-token support. Push notification delivery depends on Firebase setup.

## 7. Full System Flow

Example scenario:

1. A resident opens the Android app or web app.
2. The resident logs in.
3. The app sends the email and password to `POST /auth/login`.
4. The backend checks the database.
5. If correct, the backend returns a token. A token is like a temporary pass that proves the user is logged in.
6. The resident searches for "electrician".
7. The app sends the search to `GET /providers/search?q=electrician`.
8. The backend finds approved electricians and returns them.
9. The resident opens one provider profile.
10. The resident books the provider by entering date, time, address, and job description.
11. The backend saves the booking as `pending`.
12. The provider sees the booking request.
13. The provider accepts the booking.
14. The backend changes the booking to `accepted` and marks the provider as `busy`.
15. After doing the job, the provider requests completion.
16. The resident confirms completion.
17. The backend changes the booking to `completed`.
18. If there is no problem, the resident may leave a review.
19. If there is a problem, the resident submits a complaint.
20. Admin sees the complaint, reviews it, messages the parties, and resolves it.

Behind the scenes, every step is a request from a frontend to the backend, and every important record is stored in SQLite.

## 8. Defense Questions And Answers

### How does your system work?

Zaria ServiceConnect connects residents with service providers. Residents search for providers and create bookings. Providers accept or decline bookings. Admin approves providers and handles complaints. All apps send requests to the FastAPI backend, and the backend stores data in SQLite.

### Why did you choose this architecture?

I separated the system into frontend, backend, and database because each part has a clear job. The frontend is for users to interact with. The backend contains the rules and logic. The database stores the information. This makes the system easier to understand, test, and improve.

### What is the backend responsible for?

The backend handles login, registration, provider approval, provider search, booking rules, complaint handling, messages, notifications, and database operations.

### What is an API?

An API is a controlled way for one software part to talk to another. In this project, the web app, Android app, and admin dashboard use API endpoints to send requests to the backend.

### How does booking work?

A resident selects a provider and submits booking details. The backend checks that the resident is logged in, the provider exists, the provider is approved, and the provider is not offline. Then it saves the booking as pending. The provider can accept or decline it. Later, the provider requests completion and the resident confirms it.

### How is data stored?

Data is stored in SQLite. SQLite is a simple database stored as a file. The backend uses tables such as users, providers, bookings, complaints, messages, notifications, and reviews.

### How does admin control the system?

Admin logs into the admin dashboard. Admin can view users, approve or reject providers, view bookings, manage complaints, send complaint messages, suspend providers, and activate or deactivate users.

### Why must providers be approved?

Provider approval protects residents. A provider uploads verification documents during registration, and admin reviews them before the provider becomes visible for booking.

### How does the complaint system work?

A resident can complain about their own booking. The backend saves the complaint and notifies admin and the provider. Admin reviews the complaint, updates its status, can message both sides, and can record actions like warning or suspension.

### What happens if login fails?

The backend returns an error saying the email or password is incorrect. The frontend shows that error to the user, and no token is saved.

### What happens if a provider is offline?

The backend blocks new bookings for that provider. This prevents residents from booking someone who has said they are not available.

### What happens if something fails?

The backend sends an error response. The frontend catches the error and displays a message. For example, if a resident tries to book without an address, the backend rejects it and tells the app what is missing.

### Is this system scalable?

It is good for an MVP and project demonstration. SQLite is simple and works well for small systems. For a larger production system with many users, the database could later be changed to PostgreSQL or another server database.

### What is your strongest feature?

The strongest feature is the complete workflow: provider registration and approval, resident search, booking, availability, complaints, admin actions, and notifications all connect through one backend.

## 9. Simple Architecture Diagram

```text
Resident Web App  ------\
Provider Web App  -------\
Android App       --------> FastAPI Backend ------> SQLite Database
Admin Dashboard   -------/
```

Explanation:

- The web app, Android app, and admin dashboard are user interfaces.
- They all talk to the same backend.
- The backend checks rules and controls access.
- The backend reads from and writes to the SQLite database.
- The database stores the permanent information.

Very simple version:

```text
Android App ---> Backend ---> Database
Web App ------> Backend ---> Database
Admin --------> Backend ---> Database
```

## Final Defense Summary

You can explain the whole project like this:

"Zaria ServiceConnect is a platform that connects residents in Zaria with verified service providers. The resident can search for a provider, make a booking, track the job, and complain if there is a problem. Providers can register, wait for admin approval, receive booking requests, update availability, and manage their jobs. Admin controls the platform by approving providers, viewing users and bookings, and resolving complaints. The web app, Android app, and admin dashboard all talk to the FastAPI backend, and the backend stores all information in SQLite."
