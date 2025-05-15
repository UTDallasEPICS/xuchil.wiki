# Xuchil
Welcome to the Xuchil wiki!

## Conceptual Overview
The purpose of Xuchil is to
- Provide a view of the inventory and production activities
- Add and remove inventory based off of incoming shipments and delivieries
- Track and record production times that provide into how much each worker works

## Functional Requirements
- **User Authentication:** Users must be able to log in to their accounts
- **Time Tracking:** Users can log time spent on producing products
- **Inventory Management:** View, add, or remove inventory (materials and products)
- **Order Management:** View and manage current and past orders

### Users/Roles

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