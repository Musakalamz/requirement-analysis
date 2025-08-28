# Requirement Analysis in Software Development

This repository focuses on **Requirement Analysis**, the foundation of software development.  
It uses a **Booking Management System** as a case study to document, analyze, and structure requirements for real-world applications.

---

## What is Requirement Analysis?

Requirement Analysis is the process of identifying, documenting, and managing the needs and expectations of stakeholders for a software system.

It ensures that:

- Developers clearly understand what to build.
- Clients and end-users get a system that meets their goals.
- The project stays aligned with business objectives.

In the **Software Development Lifecycle (SDLC)**, requirement analysis is critical because it serves as the blueprint that guides all later stages, from design to testing and deployment.

---

## Why is Requirement Analysis Important?

Requirement Analysis plays a vital role in project success. It is important because:

1. **Clarity and Alignment** – It ensures all stakeholders (developers, clients, users) share a common understanding of the project goals.
2. **Reduced Risk of Failure** – Clearly defined requirements help avoid costly mistakes, misunderstandings, or missed features.
3. **Better Project Planning** – Accurate requirements support realistic timelines, budgeting, and resource allocation.

---

## Key Activities in Requirement Analysis

Requirement Analysis typically involves the following key activities:

- **Requirement Gathering** – Collecting information from stakeholders through interviews, surveys, or workshops.
- **Requirement Elicitation** – Drawing out requirements by asking the right questions and engaging stakeholders effectively.
- **Requirement Documentation** – Writing clear, structured documents that describe the system requirements.
- **Requirement Analysis and Modeling** – Organizing, refining, and modeling requirements using diagrams and structured methods.
- **Requirement Validation** – Ensuring the documented requirements meet stakeholder needs and are feasible to implement.

---

## Types of Requirements

Requirements can generally be grouped into two categories:

### Functional Requirements

These describe **what the system should do**.  
They define features, behaviors, and operations of the software.

**Examples for the Booking Management System:**

- Users can search for available rooms by date and location.
- Customers can book a room and receive confirmation via email.
- Admins can update room availability.

### Non-functional Requirements

These describe **how the system should perform**.  
They focus on qualities such as performance, security, and usability.

**Examples for the Booking Management System:**

- The system should handle up to 10,000 concurrent users.
- Bookings must be processed in less than 3 seconds.
- The system must be available 99.9% of the time.

---

## Use Case Diagrams

Use Case Diagrams are visual representations of the interactions between **actors** (users or external systems) and the system.

They help:

- Identify the roles interacting with the system.
- Show the main functionalities of the system.
- Provide a quick, high-level overview of requirements.

### Example: Booking Management System

Actors:

- Customer
- Admin
- Payment Gateway

Use Cases:

- Search for rooms
- Make a booking
- Cancel booking
- Process payment
- Manage availability

![Use Case Diagram](./alx-booking-uc.png)

---

## Acceptance Criteria

**Acceptance Criteria** are specific conditions that a feature must meet to be considered complete and acceptable by stakeholders.

They ensure:

- The development team knows exactly when a feature is “done.”
- There is a measurable way to verify the functionality.
- Alignment between business goals and user expectations.

### Example: Checkout Feature in the Booking System

**Acceptance Criteria:**

- The system must allow users to enter payment details securely.
- Only valid payment methods (credit card, debit card, PayPal) should be accepted.
- Users should receive a confirmation email after successful payment.
- If payment fails, the user should be notified and allowed to retry.

---
