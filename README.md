# 🏆 Chang'an University 7v7 Football Championship

A professional, production-ready web application for managing inter-faculty football tournaments at Chang'an University.

![Tournament Banner](https://images.unsplash.com/photo-1574629810360-7efbbe195018?w=1200)

## ✨ Features

### 🎯 Core Features
- **Modern UI/UX** - UEFA Champions League inspired design with glassmorphism effects
- **Dark Mode** - Elegant dark theme with red, black, white, and gold color scheme
- **Fully Responsive** - Mobile-first design that works on all devices
- **Smooth Animations** - Framer Motion powered transitions and effects
- **Real-time Updates** - Live score system and instant updates

### 📱 Pages Included
1. **Landing Page** - Hero section with stadium atmosphere, countdown timer, and CTAs
2. **Team Registration** - Complete form with validation and image upload
3. **Teams Gallery** - Searchable and filterable team cards
4. **Match Schedule** - Dynamic schedule with status filters
5. **Tournament Bracket** - Animated knockout bracket visualization
6. **Photo Gallery** - Lightbox enabled image gallery
7. **Sponsors** - Tiered sponsor showcase
8. **Contact** - Contact form with multiple communication channels
9. **Admin Dashboard** - Full management system

### 🔧 Admin Features
- Secure login authentication
- Team approval/rejection system
- Match score management (live updates)
- Sponsor management
- Gallery image management
- Announcement posting
- Dashboard analytics

## 🚀 Tech Stack

- **Frontend**: React 19, TypeScript, Vite
- **Styling**: Tailwind CSS 4
- **Animations**: Framer Motion
- **Icons**: Lucide React
- **Date Handling**: date-fns
- **Notifications**: React Hot Toast
- **Backend Ready**: Firebase integration ready

## 📦 Installation

```bash
# Clone the repository
git clone https://github.com/your-username/changan-football.git

# Navigate to project directory
cd changan-football

# Install dependencies
npm install

# Start development server
npm run dev
```

## 🔑 Admin Access

For demo purposes, use these credentials:
- **Email**: admin@changan.edu.cn
- **Password**: admin123

## 🌐 Deployment to Vercel

### Method 1: Vercel CLI

```bash
# Install Vercel CLI
npm i -g vercel

# Login to Vercel
vercel login

# Deploy
vercel

# For production deployment
vercel --prod
```

### Method 2: GitHub Integration

1. Push your code to GitHub
2. Go to [vercel.com](https://vercel.com)
3. Click "Import Project"
4. Select your GitHub repository
5. Configure build settings:
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
6. Click "Deploy"

### Method 3: Vercel Dashboard

1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in your project directory
3. Follow the prompts

## 🔥 Firebase Setup (Optional)

To enable backend functionality:

1. Create a Firebase project at [console.firebase.google.com](https://console.firebase.google.com)
2. Enable Firestore Database
3. Enable Storage
4. Enable Authentication
5. Copy your Firebase config
6. Create a `.env` file:

```env
VITE_FIREBASE_API_KEY=your-api-key
VITE_FIREBASE_AUTH_DOMAIN=your-auth-domain
VITE_FIREBASE_PROJECT_ID=your-project-id
VITE_FIREBASE_STORAGE_BUCKET=your-storage-bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your-messaging-sender-id
VITE_FIREBASE_APP_ID=your-app-id
```

## 📁 Project Structure

```
src/
├── components/         # Reusable components
│   ├── Header.tsx     # Navigation header
│   └── Footer.tsx     # Site footer
├── context/           # React Context providers
│   └── TournamentContext.tsx  # Main state management
├── pages/             # Page components
│   ├── LandingPage.tsx
│   ├── RegistrationPage.tsx
│   ├── TeamsPage.tsx
│   ├── SchedulePage.tsx
│   ├── BracketPage.tsx
│   ├── GalleryPage.tsx
│   ├── SponsorsPage.tsx
│   ├── ContactPage.tsx
│   └── AdminPage.tsx
├── types/             # TypeScript interfaces
│   └── index.ts
├── config/            # Configuration files
│   └── firebase.ts
├── App.tsx            # Main app component
├── main.tsx           # Entry point
└── index.css          # Global styles
```

## 🎨 Customization

### Colors

Edit the Tailwind configuration or inline classes:

- **Primary Red**: `red-600` / `red-700`
- **Gold Accent**: `yellow-500` / `yellow-600`
- **Dark Background**: `gray-900` / `black`
- **Text**: `white` / `gray-400`

### Tournament Settings

Edit `src/context/TournamentContext.tsx` to modify:
- Mock teams data
- Match schedules
- Sponsor information
- Gallery images

## 📱 Mobile Support

The application is fully responsive with:
- Hamburger menu for mobile navigation
- Touch-friendly buttons and interactions
- Optimized layouts for all screen sizes
- Swipeable galleries

## 🔒 Security Considerations

For production deployment:
1. Change admin credentials
2. Enable Firebase Security Rules
3. Add rate limiting
4. Implement proper authentication
5. Validate all user inputs server-side
6. Add CSRF protection

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License.

## 📞 Support

For support, email tournament@changan.edu.cn or open an issue on GitHub.

## 🙏 Acknowledgments

- Design inspired by UEFA Champions League
- Icons by Lucide React
- Stock photos from Unsplash
- Built with React, Vite, and Tailwind CSS

---

**Made with ⚽ for Chang'an University**
