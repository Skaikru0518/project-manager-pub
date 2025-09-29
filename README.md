# Project Manager - Full Stack Next.js Application

A modern, production-ready project management system built with Next.js 15, React 19, and TypeScript. Perfect for agencies, freelancers, and development teams who need a powerful yet simple way to manage projects, tasks, and finances.

## Live Demo

Check out the live demo: [https://project-manager-skaikru.vercel.app](https://project-manager-skaikru.vercel.app)

## Features

### Project Management
- Create and manage unlimited projects with detailed tracking
- Assign team members to projects with role-based permissions
- Track project progress with visual indicators
- Set project budgets and deadlines
- Organize with custom tags and categories

### Task Management
- Weekly task system organized by days of the week
- Bulk task upload via JSON files for quick planning
- Drag & drop task reordering
- Assign tasks to specific team members
- Mark tasks as urgent with visual indicators
- Track task completion status
- Filter and search tasks across all projects

### User Management
- Role-based access control (Admin, User)
- User levels (Junior, Medior, Senior)
- User profiles with customizable information
- Secure authentication with JWT tokens
- Password reset functionality via email

### Financial Tracking
- Track project budgets and expenses
- Manage user salaries and bonuses
- Monthly financial reports
- Revenue and expense tracking per project
- Export financial data

### Admin Dashboard
- Complete admin panel for system management
- User management and role assignment
- Project oversight and statistics
- Financial summary and analytics
- Real-time data visualization

### Design & UX
- 9 beautiful theme options (Blue, Red, Green, Orange, Purple, Pink, Yellow, Teal, Cyan)
- Dark and light mode support
- Fully responsive design (mobile, tablet, desktop)
- Modern UI built with Shadcn/ui components
- Intuitive navigation and user experience

### Security & Performance
- JWT-based authentication with Edge Runtime
- Secure password hashing with bcrypt
- Protected API routes
- Optimized database queries with Prisma
- Production-ready performance

## Tech Stack

- **Framework**: Next.js 15.5.4 (App Router)
- **Frontend**: React 19.1.1, TypeScript 5.2.2
- **Styling**: Tailwind CSS, Shadcn/ui
- **Database**: PostgreSQL with Prisma ORM 6.16.2
- **Authentication**: JWT (jose - Edge-compatible)
- **Email**: NodeMailer
- **Deployment**: Vercel-ready

## What You Get

When you purchase this project, you receive:

- Complete Next.js source code
- Full database schema with Prisma
- Authentication system with password reset
- Admin panel and user management
- Project and task management system
- Financial tracking features
- 9 pre-built themes with dark mode
- Comprehensive setup documentation
- All UI components and utilities
- Production-ready configuration
- Commercial use license
- Future updates

## Requirements

- Node.js 18 or higher
- PostgreSQL database (local or cloud)
- SMTP email service (Gmail, SendGrid, etc.)
- Basic knowledge of Next.js and React

## Setup

Setup is straightforward and takes about 10 minutes:

1. Install dependencies with `npm install`
2. Configure environment variables (database, email, secrets)
3. Run database migrations with `npx prisma db push`
4. Start the development server with `npm run dev`
5. Register your account and set admin role
6. Start building!

Complete setup instructions are included in the documentation.

## Bulk Task Upload

Save time with the bulk task upload feature! Upload multiple tasks at once using a simple JSON file format.

**How it works:**
1. Click "Bulk Upload" on any project page
2. Upload a JSON file with your tasks
3. Preview the tasks before creating them
4. All tasks are created instantly for the current week

**JSON Format Example:**
```json
{
  "tasks": [
    {
      "title": "Team meeting preparation",
      "description": "Prepare slides and agenda",
      "dayOfWeek": 0,
      "isUrgent": false
    },
    {
      "title": "Urgent bug fix",
      "dayOfWeek": 2,
      "isUrgent": true
    }
  ]
}
```

**Day numbers:** 0=Monday, 1=Tuesday, 2=Wednesday, 3=Thursday, 4=Friday, 5=Saturday, 6=Sunday

Perfect for planning your entire week in advance!

## Use Cases

This project is perfect for:

- Software development agencies managing multiple client projects
- Freelancers tracking their project portfolio
- Startups needing a custom project management tool
- Teams wanting full control over their project data
- Developers learning modern Next.js development
- Anyone needing a white-label project management solution

## Customization

The codebase is well-structured and easy to customize:

- Add custom fields to projects, tasks, or users
- Integrate with external APIs
- Customize the UI to match your brand
- Add new features or modules
- Modify the authentication flow
- Extend the financial tracking system

## License

Commercial use license included. You can:

- Use for unlimited personal or client projects
- Modify and customize as needed
- Deploy to your own infrastructure

You cannot:

- Resell or redistribute the source code
- Create competing template/theme products
- Share your license with others

Full license terms included with purchase.

## Purchase

**Get the complete source code for $X**

[Buy on Gumroad](#) | [Buy on Lemon Squeezy](#)

After purchase, you'll receive immediate access to:
- Complete source code (ZIP file)
- Setup documentation
- License agreement
- Email support

## Support

Need help? Contact the developer for support.

## Screenshots

[Add screenshots of your application here]

---

Built with Next.js, React, and TypeScript by Dante

Last updated: 2025