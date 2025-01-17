# Next.js Boilerplate Wiki

Welcome to the Next.js Boilerplate wiki! This documentation will help you understand and use our boilerplate effectively.

## Table of Contents
1. [Getting Started](#getting-started)
2. [Architecture](#architecture)
3. [Authentication](#authentication)
4. [Payment Integration](#payment-integration)
5. [Environment Setup](#environment-setup)
6. [Development Guidelines](#development-guidelines)
7. [Deployment](#deployment)
8. [Troubleshooting](#troubleshooting)

## Getting Started

### Prerequisites
- Node.js 18.x or higher
- MongoDB database
- Razorpay account
- Google OAuth credentials
- Resend API key

### Installation
1. Clone the repository
2. Install dependencies using `npm install`
3. Set up environment variables (see [Environment Setup](#environment-setup))
4. Run the development server using `npm run dev`

## Architecture

### Project Structure
```
nextjs-boilerplate/
├── app/ # App router pages and API routes
├── components/ # Reusable React components
├── lib/ # Utility functions and configurations
├── public/ # Static assets
└── styles/ # Global styles and Tailwind config
```

### Key Technologies
- **Framework**: Next.js 15 with App Router
- **Authentication**: NextAuth.js with MongoDB adapter
- **Database**: MongoDB
- **Styling**: Tailwind CSS
- **Payment**: Razorpay
- **Email**: Resend

## Authentication

### Supported Methods
1. **Magic Link Email Authentication**
   - Passwordless authentication
   - Email verification using Resend

2. **Google OAuth**
   - One-click social login
   - Profile information sync

### Implementation Details
The authentication system is implemented using NextAuth.js with MongoDB adapter. Key files:

```
javascript:app/api/auth/[...nextauth]/route.js
startLine: 1
endLine: 44
```

## Payment Integration

### Razorpay Setup
1. Create a Razorpay account
2. Get API keys from the dashboard
3. Configure webhook endpoints

### Payment Flow
1. User selects a plan
2. Backend creates Razorpay order
3. Frontend shows payment modal
4. Payment verification and subscription activation

Key implementation files:
```
javascript:app/api/razorpay/route.js
startLine: 1
endLine: 37
```

## Environment Setup

### Required Environment Variables

```
env
MongoDB
MONGODB_URI=your_mongodb_uri
NextAuth
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your_nextauth_secret
Google OAuth
GOOGLE_ID=your_google_client_id
GOOGLE_SECRET=your_google_client_secret
Resend
RESEND_API_KEY=your_resend_api_key
Razorpay
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```

## Development Guidelines

### Code Style
- Follow ESLint configuration
- Use Prettier for code formatting
- Follow component-based architecture
- Implement proper TypeScript types

### Best Practices
1. **Component Structure**
   - Keep components small and focused
   - Use proper prop typing
   - Implement error boundaries

2. **State Management**
   - Use React hooks effectively
   - Implement proper loading states
   - Handle errors gracefully

3. **Performance**
   - Implement proper code splitting
   - Use Next.js Image component
   - Optimize API calls

## Deployment

### Vercel Deployment
1. Connect your GitHub repository to Vercel
2. Configure environment variables
3. Deploy using Vercel dashboard

### Manual Deployment
1. Build the application: `npm run build`
2. Start the production server: `npm start`

## Troubleshooting

### Common Issues

1. **Authentication Issues**
   - Verify environment variables
   - Check MongoDB connection
   - Ensure proper OAuth configuration

2. **Payment Integration Issues**
   - Verify Razorpay credentials
   - Check webhook configuration
   - Monitor payment logs

3. **Build Issues**
   - Clear `.next` directory
   - Update dependencies
   - Check for TypeScript errors

### Support
For additional support:
- Create an issue in the GitHub repository
- Contact: krupesh.app@gmail.com
- Join our Discord community

---

This wiki is continuously updated. For the latest information, check the repository's README.md file.