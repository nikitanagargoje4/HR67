# HR Connect - Comprehensive HR Management System

## Project Overview
HR Connect is a comprehensive HR management system built with React, TypeScript, Express.js, and Drizzle ORM. It provides complete employee lifecycle management, attendance tracking, leave management, and payroll features.

## Architecture
- **Frontend**: React + Vite + TypeScript + Tailwind CSS + shadcn/ui
- **Backend**: Express.js + TypeScript
- **Database**: PostgreSQL with Drizzle ORM (currently using in-memory storage)
- **Authentication**: Session-based authentication with role-based access control

## Key Features
- **Employee Management**: Complete employee records with role-based access control
- **Attendance Tracking**: Web-based check-in/check-out system with status tracking
- **Leave Management**: Streamlined workflow for leave requests and approvals
- **Payroll System**: Payment record management with multiple payment modes
- **Notification System**: Real-time notifications for important events
- **Multi-role Support**: Admin, HR, Manager, Employee, and Developer roles

## Recent Changes
- **2025-09-29**: Successfully imported and configured for Replit environment
  - Fixed TypeScript compilation errors in schema and storage files
  - Added missing tsx dependency
  - Configured workflow for port 5000 with webview output
  - Set up deployment configuration for production
  - Ensured proper host configuration for Replit proxy compatibility

## User Accounts (for testing)
- **Admin**: username: `admin`, password: `admin123`
- **HR**: username: `hr`, password: `hr123`
- **Manager**: username: `manager`, password: `manager123`
- **Employee**: username: `employee`, password: `employee123`
- **Developer**: username: `developer`, password: `dev11`

## Project Structure
- `client/`: React frontend application
- `server/`: Express backend API
- `shared/`: Shared TypeScript schemas and types
- `data/`: JSON data files for initial setup

## Development
- **Start Application**: `npm run dev` (already configured as workflow)
- **Build**: `npm run build`
- **Production**: `npm run start`

## Configuration
- **Port**: 5000 (configured for Replit environment)
- **Database**: Currently using in-memory storage (MemStorage)
- **Email**: SendGrid integration available (requires API key configuration)

## User Preferences
- Using modern full-stack JavaScript architecture
- Emphasis on type safety with TypeScript
- Clean UI with shadcn/ui components
- Role-based access control for security

## Deployment
- **Target**: Autoscale deployment configured
- **Build Command**: `npm run build`
- **Start Command**: `npm run start`