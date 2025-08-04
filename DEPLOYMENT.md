# ECMO Monitoring System - Deployment Guide

## 🚀 Quick Deploy to Vercel

### Step 1: Prerequisites
- GitHub account
- Vercel account (free at vercel.com)
- Database (Neon/Supabase recommended)
- Clerk account for authentication

### Step 2: Database Setup
1. **Create a PostgreSQL database:**
   - **Neon** (recommended): https://neon.tech
   - **Supabase**: https://supabase.com
   - **Railway**: https://railway.app

2. **Get your DATABASE_URL:**
   \`\`\`
   postgresql://username:password@host:port/database?sslmode=require
   \`\`\`

### Step 3: Authentication Setup
1. **Create Clerk application:**
   - Go to https://clerk.com
   - Create new application
   - Copy your keys:
     - `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`
     - `CLERK_SECRET_KEY`

### Step 4: Deploy to Vercel
1. **Push code to GitHub**
2. **Import to Vercel:**
   - Go to https://vercel.com/dashboard
   - Click "New Project"
   - Import your GitHub repository

3. **Add Environment Variables:**
   \`\`\`env
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_live_...
   CLERK_SECRET_KEY=sk_live_...
   DATABASE_URL=postgresql://...
   NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
   NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
   NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/
   NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/
   \`\`\`

4. **Deploy:**
   - Click "Deploy"
   - Wait for build to complete

### Step 5: Initialize Database
After deployment, run database migrations:
\`\`\`bash
npm run db:push
npm run db:seed
\`\`\`

## 🌐 Accessing Your Application

### Your Live URL
After deployment, Vercel will provide you with:
- **Production URL**: `https://your-app-name.vercel.app`
- **Custom Domain** (optional): Configure in Vercel dashboard

### Default Login Credentials
The system uses Clerk authentication. Users need to:
1. **Sign Up**: Create new account at `/sign-up`
2. **Sign In**: Login at `/sign-in`

### Demo Data
The seed script creates:
- 2 demo patients (John Doe, Jane Smith)
- 7 days of sample chart entries
- Various ECMO parameters and vital signs

## 📱 Application Features

### Main Sections:
- **Dashboard** (`/`) - Patient overview
- **Charting** (`/charting/[patientId]`) - ECMO data entry
- **Trends** (`/trends`) - Data visualization
- **Reports** (`/reports`) - PDF generation
- **Users** (`/users`) - User management (Admin only)

### User Roles:
- **Admin**: Full access to all features
- **Doctor**: Patient management, charting, reports
- **Nurse**: Charting and basic patient info

## 🔧 Troubleshooting

### Common Issues:
1. **Build Errors**: Check environment variables
2. **Database Connection**: Verify DATABASE_URL
3. **Authentication**: Confirm Clerk configuration
4. **PDF Generation**: Puppeteer may need additional setup

### Support:
- Check Vercel deployment logs
- Verify all environment variables are set
- Test database connection
- Confirm Clerk webhook endpoints

## 🔒 Security Considerations

### Production Checklist:
- [ ] Use production Clerk keys
- [ ] Enable database SSL
- [ ] Set up custom domain with HTTPS
- [ ] Configure CORS policies
- [ ] Enable rate limiting
- [ ] Set up monitoring and alerts

### HIPAA Compliance:
- Use encrypted database connections
- Enable audit logging
- Implement proper access controls
- Regular security updates
\`\`\`

```plaintext file=".env.example"
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_your_publishable_key_here
CLERK_SECRET_KEY=sk_test_your_secret_key_here

# Clerk URLs
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/

# Database
DATABASE_URL=postgresql://username:password@localhost:5432/ecmo_monitoring

# App Configuration
NEXT_PUBLIC_APP_URL=http://localhost:3000
