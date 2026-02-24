# Virtual Art Gallery Platform

A complete, production-ready frontend application for a Virtual Art Gallery built with React, Vite, and plain CSS. Features role-based access control, modern UI, and comprehensive functionality for Artists, Curators, Visitors, and Administrators.

## 🎨 Features

### Public Features
- **Home Page**: Hero section, featured artworks, and call-to-action areas
- **Gallery**: Browse artworks with advanced filtering, search, and sorting
- **Artwork Details**: Detailed view of individual artworks with related suggestions
- **Virtual Tour**: Interactive gallery tour with animated transitions
- **Authentication**: Login and registration with role selection

### Role-Based Dashboards

#### Admin Dashboard
- User management (view, mock edit/delete)
- Platform analytics and statistics
- Artwork oversight
- Settings management

#### Artist Dashboard
- Upload and manage artworks
- Edit artwork details
- Delete artworks
- View sales statistics
- Track views and engagement

#### Curator Dashboard
- Create and manage exhibitions
- Assign artworks to exhibitions
- View exhibition statistics
- Track visitor engagement

#### Visitor Dashboard
- Shopping cart functionality
- Artwork favorites
- Mock checkout process
- Order history

## 🛠️ Tech Stack

- **React** - UI library with functional components and hooks
- **Vite** - Build tool and dev server
- **React Router DOM** - Client-side routing
- **Context API** - Global state management
- **Plain CSS** - Modular, organized styling (no external UI frameworks)

## 📁 Project Structure

```
ArtGallery/
├── public/
├── src/
│   ├── components/
│   │   ├── common/          # Reusable components
│   │   │   ├── Navbar.jsx
│   │   │   ├── Footer.jsx
│   │   │   ├── Sidebar.jsx
│   │   │   ├── Modal.jsx
│   │   │   └── Card.jsx
│   │   ├── artwork/         # Artwork-specific components
│   │   ├── auth/            # Authentication components
│   │   ├── admin/           # Admin components
│   │   ├── artist/          # Artist components
│   │   ├── curator/         # Curator components
│   │   └── visitor/         # Visitor components
│   ├── pages/
│   │   ├── public/          # Public pages
│   │   │   ├── HomePage.jsx
│   │   │   ├── GalleryPage.jsx
│   │   │   ├── ArtworkDetailsPage.jsx
│   │   │   ├── LoginPage.jsx
│   │   │   ├── RegisterPage.jsx
│   │   │   └── VirtualTourPage.jsx
│   │   ├── dashboards/      # Role-based dashboards
│   │   │   ├── AdminDashboard.jsx
│   │   │   ├── ArtistDashboard.jsx
│   │   │   ├── CuratorDashboard.jsx
│   │   │   └── VisitorDashboard.jsx
│   │   └── UnauthorizedPage.jsx
│   ├── layouts/
│   │   ├── MainLayout.jsx
│   │   └── DashboardLayout.jsx
│   ├── context/
│   │   └── AuthContext.jsx  # Authentication & state management
│   ├── routes/
│   │   ├── ProtectedRoute.jsx
│   │   └── AppRoutes.jsx
│   ├── data/
│   │   └── mockData.js      # Mock JSON data
│   ├── styles/
│   │   ├── variables.css    # CSS variables
│   │   ├── global.css       # Global styles
│   │   ├── components/      # Component styles
│   │   └── pages/           # Page styles
│   ├── App.jsx
│   ├── App.css
│   ├── main.jsx
│   └── index.css
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Navigate to the project directory:
```bash
cd ArtGallery
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

The application will open at `http://localhost:5173`

### Building for Production

```bash
npm run build
```

The production build will be created in the `dist` folder.

### Preview Production Build

```bash
npm run preview
```

## 🔐 Demo Credentials

Use these credentials to test different roles:

| Role | Username | Password |
|------|----------|----------|
| Admin | admin | admin123 |
| Artist | artist1 | artist123 |
| Curator | curator1 | curator123 |
| Visitor | visitor1 | visitor123 |

> **Tip**: The login page has a "Show Demo Credentials" button for quick access!

## 🗺️ Routing Structure

### Public Routes
- `/` - Home Page
- `/gallery` - Browse Artworks
- `/artwork/:id` - Artwork Details
- `/tour` - Virtual Gallery Tour
- `/login` - Login Page
- `/register` - Register Page

### Protected Routes (Role-Based)
- `/admin/*` - Admin Dashboard & Features
- `/artist/*` - Artist Dashboard & Features
- `/curator/*` - Curator Dashboard & Features
- `/visitor/*` - Visitor Dashboard & Features
- `/unauthorized` - Access Denied Page

## 🎯 Key Features Explained

### Role-Based Access Control
- Different dashboards for each user role
- Protected routes with automatic redirection
- Unauthorized access handling

### State Management
- Global authentication state via Context API
- Shopping cart persistence with localStorage
- Artwork management across the application

### UI/UX
- Fully responsive design (mobile, tablet, desktop)
- Smooth transitions and hover effects
- Modal components for forms
- Toast/alert notifications
- Loading states

### Mock Data
- Pre-populated artworks with images (via Unsplash)
- User accounts for all roles
- Exhibition data
- Analytics data

## 📱 Responsive Design

The application is fully responsive with breakpoints for:
- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

## 🎨 Styling Approach

- **Modular CSS**: Organized by components and pages
- **CSS Variables**: Consistent theming and easy customization
- **No External Frameworks**: Pure CSS for lightweight performance
- **BEM-inspired**: Clear class naming conventions

## 🔄 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## 🌟 Future Enhancements

Potential features for expansion:
- Backend integration with REST API
- Real authentication with JWT
- Payment gateway integration
- Real-time chat for artist-visitor communication
- Advanced search with filters
- Artwork recommendations AI
- Social sharing features
- Email notifications
- Multi-language support

## 📝 License

This project is created for educational purposes.

## 👨‍💻 Development

The application uses:
- **Vite** for fast development and building
- **React Router v6** for routing
- **Context API** for state management
- **LocalStorage** for data persistence

## 🤝 Contributing

This is a demonstration project. Feel free to fork and customize for your needs!

## 📧 Support

For questions or issues, please refer to the documentation in the code comments.

---

**Built with ❤️ using React + Vite**
