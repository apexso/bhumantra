# Bhumantra Vivah - Sacred Bhumihar Matrimony Platform

A specialized matrimonial web application designed specifically for the Bhumihar community, helping users create meaningful connections through intelligent, culturally-sensitive profile matching.

## 🌟 Features

### Authentication System
- **Phone-based Registration**: Secure signup using Indian mobile numbers with country code (+91)
- **OTP Verification**: One-time SMS verification during initial registration
- **Password Login**: Subsequent logins use phone number + password
- **Session Management**: Secure session-based authentication
- **Immutable Phone Numbers**: Phone numbers cannot be changed after signup for security

### Indian Matrimonial Design
- **Cultural Theme**: Beautiful saffron and golden gradient design
- **Traditional Colors**: Authentic Indian matrimonial color palette (saffron, beige, cream)
- **Responsive Design**: Mobile-first approach with progressive enhancement
- **Indian Typography**: Playfair Display and Poppins fonts for elegant readability

### Profile Management
- **Comprehensive Profiles**: Detailed matrimonial information including:
  - Personal details (age, education, occupation)
  - Cultural information (gotra, mool, native place)
  - Professional details (income, job type)
  - Family background and preferences
- **Smart Matching**: Intelligent profile suggestions based on preferences
- **Profile Privacy**: Controlled access to contact information

### Credit-Based System
- **Daily Credits**: 10 free credits allocated daily
- **Tiered Pricing**: 1 credit for profile viewing, 2 credits for contact reveal
- **Usage Tracking**: Comprehensive logging of credit expenditure
- **Contact Information**: Secure revelation of phone, WhatsApp, and email details

## 🛠️ Technology Stack

### Frontend
- **React 18** with TypeScript for modern component architecture
- **Vite** for fast development and optimized builds
- **Tailwind CSS** for utility-first styling
- **ShadCN UI** components for consistent design
- **TanStack React Query** for server state management
- **Wouter** for lightweight client-side routing
- **React Hook Form + Zod** for form validation

### Backend
- **Express.js** with TypeScript for RESTful API
- **PostgreSQL** with Drizzle ORM for type-safe database operations
- **Session-based Authentication** with PostgreSQL storage
- **Fast2SMS Integration** for OTP delivery
- **Comprehensive Logging** for monitoring and debugging

### Database
- **PostgreSQL** hosted on Neon serverless platform
- **Drizzle ORM** for type-safe database operations
- **Automated Migrations** with schema versioning
- **Session Storage** for authentication persistence

## 🚀 Getting Started

### Prerequisites
- Node.js 20+
- PostgreSQL database
- Fast2SMS API key (for SMS functionality)

### Environment Variables
Create a `.env` file with:
```
DATABASE_URL=your_postgresql_connection_string
SESSION_SECRET=your_session_secret
FAST2SMS_API_KEY=your_fast2sms_api_key
```

### Installation
```bash
# Install dependencies
npm install

# Set up database schema
npm run db:push

# Start development server
npm run dev
```

The application will be available at `http://localhost:5000`

## 📱 Usage

### For Users
1. **Sign Up**: Register with your Indian mobile number
2. **Verify**: Enter the OTP received via SMS
3. **Create Profile**: Fill in your detailed matrimonial information
4. **Browse Profiles**: Use daily credits to view potential matches
5. **Connect**: Reveal contact information of interested profiles

### For Administrators
- Monitor user activity through comprehensive logging
- Track credit usage and profile interactions
- Manage user accounts and verification status

## 🏗️ Project Structure

```
├── client/                 # React frontend application
│   ├── src/
│   │   ├── components/    # Reusable UI components
│   │   ├── pages/         # Route-based page components
│   │   ├── hooks/         # Custom React hooks
│   │   └── lib/           # Utility functions and configurations
├── server/                # Express backend application
│   ├── routes.ts          # API route definitions
│   ├── storage.ts         # Database operations
│   ├── sms.ts            # SMS service integration
│   └── db.ts             # Database connection
├── shared/                # Shared TypeScript types and schemas
│   └── schema.ts          # Database schema definitions
└── attached_assets/       # Static assets and images
```

## 🔐 Security Features

- **Phone Number Verification**: OTP-based verification for all registrations
- **Session Security**: Secure session management with PostgreSQL storage
- **Input Validation**: Comprehensive validation using Zod schemas
- **Rate Limiting**: Credit-based system prevents abuse
- **Data Privacy**: Controlled access to personal information

## 🎨 Design Philosophy

- **Cultural Authenticity**: Designed specifically for Indian matrimonial traditions
- **User-Centric**: Simplified signup process with minimal required information
- **Privacy-First**: Credit-based system ensures serious intent
- **Mobile-Optimized**: Responsive design for mobile-first users
- **Accessibility**: ARIA-compliant components with keyboard navigation

## 📊 Features in Detail

### Authentication Flow
1. User enters first name, last name, phone number, and password
2. System sends OTP to registered phone number
3. User verifies phone with OTP code
4. Account created with 10 daily credits
5. Subsequent logins use phone + password only

### Profile Creation
- Step-by-step profile creation wizard
- Indian-specific data including states, districts, gotras
- Professional and educational information
- Family background and preferences
- Photo upload and verification

### Matching System
- Advanced filtering based on age, education, location
- Cultural compatibility matching (gotra, community)
- Professional compatibility (income, occupation)
- Preference-based filtering system

## 🌐 Deployment

The application is designed for deployment on modern cloud platforms:
- **Frontend**: Static hosting (Vercel, Netlify)
- **Backend**: Server hosting (Railway, Render, Heroku)
- **Database**: PostgreSQL (Neon, Supabase, AWS RDS)

## 📝 License

This project is proprietary software developed for the Bhumihar community matrimonial platform.

## 🤝 Contributing

This is a private project. For feature requests or bug reports, please contact the development team.

## 📞 Support

For technical support or matrimonial assistance, please contact:
- Email: support@bhumantra.com
- Phone: +91-XXXXXXXXXX

---

**Bhumantra Vivah** - Connecting hearts, preserving traditions 🙏