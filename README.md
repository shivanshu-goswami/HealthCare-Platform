# 🏥 Doctors Appointment Platform - Full Stack Healthcare Application

A comprehensive healthcare platform built with **Next.js 15**, **Prisma**, **Clerk Authentication**, **Tailwind CSS**, and **Vonage Video API** for seamless doctor-patient consultations.

## 🔗 Live Demo

**[🌐 View Live Application](https://careconnect-healthplatform.netlify.app/)**

### 🏠 **Homepage & Landing**
![Homepage](./public/readme/Preview%20short.png)
*Modern landing page showcasing the platform's key features and benefits*

### 📱 **Platform Overview**
<div align="center">
    <table>
        <tr>
            <td align="center">
                <img src="./public/readme/Admin.png" alt="Admin Dashboard" width="300"/>
                <br/>
                <em>Admin Dashboard - Manage doctors and platform operations</em>
            </td>
            <td align="center">
                <img src="./public/readme/Doctor.png" alt="Doctor Dashboard" width="300"/>
                <br/>
                <em>Doctor Dashboard - Manage appointments and consultations</em>
            </td>
            <td align="center">
                <img src="./public/readme/Patient.png" alt="Patient Dashboard" width="300"/>
                <br/>
                <em>Patient Dashboard - Book appointments and manage health</em>
            </td>
        </tr>
    </table>
</div>

## ✨ Features

- 🔐 **Multi-role Authentication** (Patient, Doctor, Admin) with Clerk
- 📅 **Appointment Booking System** with real-time availability
- 💬 **Video Consultations** powered by Vonage Video API
- 💳 **Credit-based Payment System** for consultations
- 🏥 **Doctor Verification System** with admin approval
- 📊 **Comprehensive Dashboards** for all user roles
- 💰 **Payout Management** for doctors
- 📱 **Responsive Design** with dark theme support
- 🔍 **Doctor Search & Filtering** by specialty

## 🛠️ Tech Stack

- **Frontend**: Next.js 15, React 19, Tailwind CSS
- **Backend**: Next.js API Routes, Prisma ORM
- **Database**: PostgreSQL (or your preferred database)
- **Authentication**: Clerk
- **Video Calls**: Vonage Video API
- **UI Components**: Radix UI, Shadcn/ui
- **Styling**: Tailwind CSS with custom themes
- **Form Handling**: React Hook Form with Zod validation
- **Notifications**: Sonner

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ 
- npm or yarn
- PostgreSQL database (or any database supported by Prisma)

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd doctors-appointment-platform
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the root directory with the following variables:

   ```env
   # Database
   DATABASE_URL="your_database_url"
   # Clerk Authentication
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
   CLERK_SECRET_KEY=your_clerk_secret_key
   NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
   NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
   NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/onboarding
   NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/onboarding

   # Vonage Video API (for video consultations)
   VONAGE_PRIVATE_KEY=path_to_your_vonage_private_key
   ```

4. **Set up the database**
   ```bash
   npx prisma generate
   npx prisma db push
   ```

5. **Run the development server**
   ```bash
   npm run dev
   ```

6. **Open your browser**
   
   Navigate to [http://localhost:3000](http://localhost:3000)

## 📁 Project Structure

```
doctors-appointment-platform/
├── actions/                 # Server actions
│   ├── admin.js            # Admin management
│   ├── appointments.js     # Appointment handling
│   ├── doctor.js           # Doctor-specific actions
│   ├── onboarding.js       # User onboarding
│   └── payout.js           # Payment processing
├── app/                    # Next.js app directory
│   ├── (main)/             # Main application routes
│   │   ├── admin/          # Admin dashboard
│   │   ├── appointments/   # Appointment pages
│   │   ├── doctor/         # Doctor dashboard
│   │   ├── doctors/        # Doctor listings
│   │   ├── onboarding/     # User onboarding
│   │   └── video-call/     # Video consultation
│   ├── globals.css         # Global styles
│   └── layout.js           # Root layout
├── components/             # Reusable components
│   ├── ui/                 # UI components
│   ├── appointment-card.jsx
│   ├── header.jsx
│   └── page-header.jsx
├── hooks/                  # Custom React hooks
├── lib/                    # Utility functions
│   ├── checkUser.js        # User verification
│   ├── data.js             # Static data
│   ├── prisma.js           # Database client
│   ├── specialities.js     # Medical specialties
│   └── utils.js            # Utility functions
└── prisma/                 # Database schema
```

## 👥 User Roles

### 🏥 **Admin**
- Approve/reject doctor applications
- Manage payout requests
- Monitor platform activity
- Access comprehensive analytics

### 👨‍⚕️ **Doctor**
- Complete verification process
- Set availability slots
- Conduct video consultations
- Manage appointment notes
- Request payouts for earned credits

### 👤 **Patient**
- Browse and book appointments
- Join video consultations
- Purchase consultation credits
- View appointment history

## 🔧 Key Features Implementation

### Authentication Flow
- Multi-step onboarding with role selection
- Doctor verification with credential upload
- Admin approval process

### Appointment System
- Real-time availability checking
- Credit-based booking system
- Automatic status updates

### Video Consultations
- Secure video calls with Vonage API
- Session recording capabilities
- Call quality monitoring

### Payment Processing
- Credit purchase system
- Doctor earnings tracking
- Automated payout processing

## 🚀 Deployment

### Build for Production
```bash
npm run build
npm start
```

### Environment Setup
Make sure all environment variables are properly configured for your production environment.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Support

For support, email goswamishivanshu47@gmail.com or create an issue in this repository.
