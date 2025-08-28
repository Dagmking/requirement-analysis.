# Requirement Analysis in Software Development

This repository is for learning how to do Requirement Analysis using a Booking Management System example.

## What is Requirement Analysis?
Requirement Analysis means finding out what the users and the business want from a system. 
It’s about asking questions, writing down answers, and making sure developers know exactly what to build.

## Why is Requirement Analysis Important?
1. Makes sure everyone understands the project the same way.
2. Helps to find problems early (saves time and money).
3. Gives developers a clear plan to follow.

## Key Activities in Requirement Analysis
- **Gathering**: Collect needs from users (interviews, surveys).
- **Elicitation**: Ask more questions to find hidden needs.
- **Documentation**: Write requirements clearly.
- **Analysis & Modeling**: Organize with diagrams or charts.
- **Validation**: Check with users if requirements are correct.

## Types of Requirements

### Functional (What the system should do)
- Users can create, update, or cancel bookings.
- System sends confirmation emails.
- Admins can generate booking reports.

### Non-functional (How the system should work)
- Supports 1000+ users at the same time.
- Pages load in less than 2 seconds.
- Data is encrypted for safety.

## Use Case Diagrams
A Use Case Diagram shows who (actors) can do what (actions) with the system.

![Booking System Use Case](./alx-booking-uc.png)

## Acceptance Criteria
Acceptance Criteria = rules to check if a feature works correctly.

Example for Checkout Feature:
- User can select a booking and go to checkout.
- System shows the total price.
- Payment is processed successfully.
- User gets an email confirmation.
- Checkout fails if required info is missing.
