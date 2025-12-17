# Hapsay 360 Backend

A comprehensive Node.js and Express-based backend system for the Hapsay 360 police administration platform. This API provides complete functionality for managing police stations, personnel, announcements, blotters, clearances, and emergency SOS requests.

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Environment Configuration](#environment-configuration)
- [Getting Started](#getting-started)
- [API Endpoints](#api-endpoints)
- [Database Models](#database-models)
- [Authentication](#authentication)
- [Scripts](#scripts)
- [Contributing](#contributing)

## Overview

Hapsay 360 Backend is a RESTful API that serves the Hapsay 360 admin dashboard and citizen-facing applications. It handles user authentication, police station management, officer management, citizen applications, and real-time emergency requests.

### Key Features

- **User Authentication**: JWT-based authentication with password management
- **Police Station Management**: Create, update, and manage police stations
- **Officer Management**: Manage police personnel and their assignments
- **Announcements**: Create and distribute announcements to users
- **Blotter Management**: Record and manage incident reports
- **Clearance Applications**: Process clearance application workflows
- **SOS Requests**: Handle emergency SOS requests from citizens
- **File Uploads**: Cloudinary integration for secure file storage
- **PDF Generation**: Generate reports and documents

## Tech Stack

- **Runtime**: Node.js (ES Modules)
- **Framework**: Express.js v5.1.0
- **Database**: MongoDB with Mongoose v8.20.1
- **Authentication**: JSON Web Tokens (JWT)
- **Security**: bcryptjs for password hashing
- **File Storage**: Cloudinary
- **File Upload**: Multer v2.0.2
- **PDF Generation**: PDFKit
- **Development**: Nodemon for hot-reload
- **Utilities**: dotenv, cors, nanoid, node-fetch

## Project Structure

```
src/
├── index.js                 # Application entry point
├── controllers/             # Business logic for each feature
│   ├── announcement.controller.js
│   ├── application.controller.js
│   ├── appointment.controller.js
│   ├── auth.controller.js
│   ├── blotter.controller.js
│   ├── clearance.controller.js
│   ├── officer.controller.js
│   ├── payment.controller.js
│   ├── policeStation.controller.js
│   ├── sos.controller.js
│   └── users.controller.js
├── routes/                  # API route definitions
│   ├── announcement.routes.js
│   ├── application.routes.js
│   ├── appointment.routes.js
│   ├── auth.routes.js
│   ├── blotter.routes.js
│   ├── clearance.routes.js
│   ├── index.js
│   ├── officer.routes.js
│   ├── payment.routes.js
│   ├── policeStation.routes.js
│   ├── sos.routes.js
│   └── users.routes.js
├── models/                  # Database schemas
│   ├── Announcement.js
│   ├── ApplicationProfile.js
│   ├── Appointment.js
│   ├── Blotter.js
│   ├── ClearanceApplication.js
│   ├── Officer.js
│   ├── Payment.js
│   ├── PoliceStation.js
│   ├── SOSRequest.js
│   ├── User.js
│   └── index.js
├── middlewares/             # Custom middleware
│   └── authMiddleware.js
├── lib/                     # Utility libraries
│   ├── db.js               # Database connection
│   └── idGenerator.js      # Custom ID generation
├── utils/                   # Helper utilities
│   ├── asyncHandler.js     # Async error handling
│   └── upload.js           # File upload configuration
└── scripts/                 # Utility scripts
    ├── dropUsernameIndex.js
    ├── migrateBlotterAttachments.js
    └── populateCustomIds.js
```

## Installation

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- MongoDB database (local or cloud-based)
- Cloudinary account (for file uploads)

### Steps

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd Hapsay360Backend
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Configure environment variables** (see [Environment Configuration](#environment-configuration))
   ```bash
   cp .env.example .env
   ```

## Environment Configuration

Create a `.env` file in the root directory with the following variables:

```env
# Server Configuration
PORT=3000
NODE_ENV=development

# Database
MONGODB_URI=mongodb://localhost:27017/hapsay360

# JWT Configuration
JWT_SECRET=your_jwt_secret_key_here
JWT_EXPIRY=7d

# CORS Configuration
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:5173,https://yourdomain.com

# Cloudinary Configuration
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Email Configuration (if applicable)
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USER=your_email@gmail.com
MAIL_PASS=your_email_password
```

### Configuration Details

- **PORT**: Server port (default: 3000)
- **MONGODB_URI**: MongoDB connection string
- **JWT_SECRET**: Secret key for signing JWTs (use a strong, random value)
- **JWT_EXPIRY**: JWT token expiration time
- **ALLOWED_ORIGINS**: Comma-separated list of allowed CORS origins
- **CLOUDINARY\_\***: Cloudinary credentials for file uploads

## Getting Started

### Development Mode

Start the development server with hot-reload:

```bash
npm run dev
```

The server will start on `http://localhost:3000` by default and automatically restart when files change.

### Production Mode

Start the production server:

```bash
npm start
```

### Verify Installation

Test the API with:

```bash
curl http://localhost:3000/api/health
```

## API Endpoints

### Authentication Routes (`/api/auth`)

- `POST /register` - User registration
- `POST /login` - User login
- `POST /refresh-token` - Refresh JWT token
- `POST /forgot-password` - Request password reset
- `POST /reset-password` - Reset password with token

### Users Routes (`/api/users`)

- `GET /` - Get all users (admin only)
- `GET /:id` - Get user by ID
- `PUT /:id` - Update user profile
- `DELETE /:id` - Delete user account

### Police Stations Routes (`/api/stations`)

- `GET /` - Get all police stations
- `POST /` - Create new police station (admin only)
- `GET /:id` - Get police station details
- `PUT /:id` - Update police station (admin only)
- `DELETE /:id` - Delete police station (admin only)

### Officers Routes (`/api/officers`)

- `GET /` - Get all police officers
- `POST /` - Create new officer (admin only)
- `GET /:id` - Get officer details
- `PUT /:id` - Update officer (admin only)
- `DELETE /:id` - Delete officer (admin only)

### Announcements Routes (`/api/announcements`)

- `GET /` - Get all announcements
- `POST /` - Create announcement (admin only)
- `GET /:id` - Get announcement details
- `PUT /:id` - Update announcement (admin only)
- `DELETE /:id` - Delete announcement (admin only)

### Blotter Routes (`/api/blotters`)

- `GET /` - Get all blotter entries
- `POST /` - Create blotter entry
- `GET /:id` - Get blotter entry details
- `PUT /:id` - Update blotter entry
- `DELETE /:id` - Delete blotter entry

### Clearance Routes (`/api/clearances`)

- `GET /` - Get all clearance applications
- `POST /` - Create clearance application
- `GET /:id` - Get clearance application details
- `PUT /:id` - Update clearance application
- `DELETE /:id` - Delete clearance application

### SOS Routes (`/api/sos`)

- `GET /` - Get all SOS requests
- `POST /` - Create SOS request
- `GET /:id` - Get SOS request details
- `PUT /:id` - Update SOS request (admin only)

### Applications Routes (`/api/applications`)

- `GET /` - Get all applications
- `POST /` - Create application
- `GET /:id` - Get application details
- `PUT /:id` - Update application

### Appointments Routes (`/api/appointments`)

- `GET /` - Get all appointments
- `POST /` - Create appointment
- `GET /:id` - Get appointment details
- `PUT /:id` - Update appointment

### Payments Routes (`/api/payments`)

- `GET /` - Get all payments
- `POST /` - Create payment
- `GET /:id` - Get payment details

## Database Models

### User Model

Stores user account information, contact details, and authentication credentials.

**Fields**: username, email, password, firstName, lastName, phone, address, userType, isActive

### Officer Model

Represents police personnel with badge numbers, ranks, and assignments.

**Fields**: badgeNumber, firstName, lastName, rank, policeStation, phone, email, status, joiningDate

### PoliceStation Model

Stores police station information and administrative details.

**Fields**: name, location, coordinates, contactNumber, email, commanderName, district

### Announcement Model

Manages announcements for distribution to users.

**Fields**: title, content, priority, author, createdDate, expiryDate, isActive

### Blotter Model

Records incident reports and events.

**Fields**: incidentType, location, description, reportedBy, assignedOfficer, status, attachments

### ClearanceApplication Model

Tracks clearance request workflows.

**Fields**: applicantName, applicantId, purpose, requestDate, status, approvedBy, expiryDate

### SOSRequest Model

Manages emergency SOS requests.

**Fields**: requesterName, location, emergencyType, priority, status, respondingOfficer, timestamp

### Appointment Model

Manages appointments for various services.

**Fields**: appointeeId, appointeeType, scheduledDate, time, purpose, status, notes

### Application Model

Handles citizen applications for services.

**Fields**: applicantName, applicationId, applicationDate, applicationStatus, documents

### Payment Model

Records financial transactions.

**Fields**: paymentId, amount, paymentMethod, status, date, description

## Authentication

The API uses **JWT (JSON Web Tokens)** for authentication.

### How It Works

1. User logs in with credentials
2. Server validates and returns a JWT token
3. Client includes the token in the `Authorization: Bearer <token>` header
4. Server validates the token on protected routes
5. Token expires after the configured period (default: 7 days)

### Protected Routes

Most routes require authentication. Include the JWT token in the request header:

```bash
curl -H "Authorization: Bearer YOUR_JWT_TOKEN" http://localhost:3000/api/users
```

### Admin Routes

Certain routes are restricted to admin users. The `authMiddleware` checks user role and authorization level.

## Scripts

### Run Utility Scripts

```bash
# Drop the username index from the database
npm run drop-username-index

# Populate custom IDs for existing records
npm run populate-custom-ids

# Migrate blotter attachments
npm run migrate-blotter-attachments
```

### Custom ID Generation

The system uses custom ID generation via the `idGenerator.js` utility for creating unique, readable identifiers for records.

## Error Handling

The API uses centralized error handling via the `asyncHandler` utility. All errors return consistent JSON responses:

```json
{
  "success": false,
  "message": "Error description",
  "error": "Error details"
}
```

## File Uploads

File uploads are handled through **Multer** and stored on **Cloudinary**. The `upload.js` utility configures upload middleware.

Supported features:

- Image uploads (PNG, JPG, GIF)
- Document uploads (PDF, DOC)
- Multiple file uploads
- File size limits (50MB for JSON payloads)

## Development Guidelines

- Use async/await with the `asyncHandler` wrapper
- Follow the MVC pattern: Models, Controllers, Routes
- Add validation on input data
- Use meaningful error messages
- Keep controllers focused on business logic
- Test endpoints before committing

## Troubleshooting

### Database Connection Issues

- Verify MongoDB URI in `.env`
- Ensure MongoDB server is running
- Check network connectivity

### JWT Token Errors

- Verify JWT_SECRET is set in `.env`
- Check token expiration
- Ensure token format is correct (Bearer <token>)

### File Upload Issues

- Verify Cloudinary credentials
- Check file size limits
- Ensure proper MIME types

### CORS Errors

- Add the client URL to ALLOWED_ORIGINS in `.env`
- Verify credentials flag is set if needed

## Contributing

1. Create a feature branch (`git checkout -b feature/feature-name`)
2. Commit changes (`git commit -m 'Add feature-name'`)
3. Push to branch (`git push origin feature/feature-name`)
4. Create a Pull Request

## License

ISC

## Support

For issues, questions, or suggestions, please contact the development team or open an issue in the repository.
