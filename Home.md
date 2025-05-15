# Xuchil
Welcome to the Xuchil wiki!

## Conceptual Overview
The purpose of Xuchil is to
- Provide a view of the inventory and production activities
- Add and remove inventory based off of incoming shipments and delivieries
- Track and record production times that provide into how much each worker works

## Functional Requirements

- **User Authentication:** Users must be able to log in to their accounts
  - Secure login with username and password
  - Role-based access (e.g. worker, manager)
  - Session persistence for active users

- **Time Tracking:** Users can log time spent on producing products
  - Start and stop timers for specific tasks or product batches
  - Manual time starts, pauses, and ends for each task
  - Associate time logs with specific users and products
  - View summaries of time worked per day/week/batch

- **Inventory Management:** View, add, or remove inventory (materials and products)
  - Display current inventory levels for materials and finished products
  - Set minimum thresholds to keep the product/material quantity above
  - Update with outgoing deliveries, changes, etc.

- **Order Management:** View and manage current and past orders
  - List current production orders and their statuses
  - View detailed history of fulfilled orders
  - Add new customer or internal orders to the system
  - Track order fulfillment progress and completion dates

## Users/Roles

#### Worker
- Manage inventory
- Log products worked on
- Log time worked
- Check out batch post completion

#### Manager
- Can check how much time each worker worked
- Admin privileges ~ add/remove workers
- Calculate pay for each worker
- Manage inventory
- Log products worked on
- Log time worked
- Check out batch post completion

## Third Party Integrations
- N/A ~ this application is for internal use only

## Tech Stack
- Frontend/Backend - Next.js
- Database - SQLite and Prisma
- Backend Testing - Postman

## Deployment Notes 
- When this project is ready to be deployed it will be deployed on Xuchil's local server