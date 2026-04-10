# Nexcart - MERN Stack Mini Project
**Developed by:** Sakshi Patil

Welcome to **Nexcart**, an eCommerce Platform built as a robust **mini project** using the MERN (MongoDB, Express.js, React, Node.js) Stack. This project demonstrates a full-featured online shopping experience tailored for local deployments, featuring secure authentication and simplified order flows.

## Core Features

- **Full-Featured Shopping Cart**: Seamless shopping cart functionality for users to add, remove, and manage products.
- **Cash On Delivery Checkout**: Simplified, frictionless checkout process using Cash On Delivery to streamline purchases.
- **Product Reviews & Ratings**: Authenticated users can leave reviews and provide ratings on purchased products.
- **Top Products Carousel**: Visually engaging hero carousel showcasing top-rated or featured products.
- **Search & Pagination**: Quickly filter products based on keywords and efficiently navigate results using pagination.
- **User Order History**: Users can create personalized profiles and track the status of their order history.
- **Admin Dashboard**: Comprehensive secure dashboard for administrators.
  - **Product Management**: Add, edit, and delete store products.
  - **User Management**: Oversee registered user accounts and modify admin roles.
  - **Order Tracking**: Access detailed payment and delivery statuses, and mark orders as "Delivered".

## Getting Started

### Prerequisites

1. Ensure you have [Node.js](https://nodejs.org/) installed on your machine.
2. Ensure MongoDB is running locally or obtain a MongoDB URI from [MongoDB Atlas](https://www.mongodb.com/cloud/atlas).

### Environmental Setup

Rename the `.env.example` file to `.env` in the root directory and provide the necessary configuration:

```dotenv
NODE_ENV=development
PORT=5000
JWT_SECRET=ADD_YOUR_JWT_SECRET_HERE
MONGO_URI=ADD_YOUR_MONGO_URI_HERE
PAGINATION_MAX_LIMIT=12
```

### Installation

Install the required dependencies for both the backend server and frontend React application:

```bash
# Install backend dependencies
npm install

# Install frontend dependencies
cd frontend
npm install
```

## Running the Application

To run both the server and client concurrently for local development, run the following from the root directory:

```bash
npm run dev
```

The application will start with the frontend accessible at `http://localhost:3000` and the backend strictly handling API routes on `http://localhost:5000`.

## Database Seeding

To quickly populate your store with a curated list of sample products and users, run the seeder script.
*Note: This command resets the database collections entirely before inserting fresh data.*

```bash
# Seed the database
npm run data:import

# Wipe all data
npm run data:destroy
```

### Sample Admin Credentials
Once the database has been seeded, you can test the application using the following mock credentials:

- **Admin Login:**
  - Email: admin@admin.com
  - Password: admin123

- **Customer Login:**
  - Email: john@email.com
  - Password: john123

---
*Happy coding and enjoy exploring Nexcart!*
