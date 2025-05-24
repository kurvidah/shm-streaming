# SHM Streaming - Frontend

A modern React-based frontend application for the SHM Streaming platform, providing an intuitive user interface for content streaming, user management, and administrative operations.

## Overview

The frontend is built with React 18 and TypeScript, offering a responsive and interactive streaming experience. It features separate interfaces for end users and administrators, with comprehensive content discovery, streaming capabilities, and management tools.

## Technology Stack

- **React 18** - Modern React with hooks and concurrent features
- **TypeScript** - Type-safe JavaScript development
- **Vite** - Fast build tool and development server
- **Tailwind CSS** - Utility-first CSS framework
- **React Router** - Client-side routing
- **Axios** - HTTP client for API communication
- **Chart.js** - Data visualization for admin dashboard
- **HLS.js** - HTTP Live Streaming support
- **React Player** - Video player component
- **Lucide React** - Modern icon library

## Project Structure

```
frontend/
├── public/                 # Static assets
├── src/
│   ├── components/        # Reusable UI components
│   │   ├── AdminSidebar.tsx
│   │   ├── Footer.tsx
│   │   ├── HeroSlider.tsx
│   │   ├── LoadingSpinner.tsx
│   │   ├── MovieCard.tsx
│   │   ├── Navbar.tsx
│   │   ├── StatCard.tsx
│   │   └── UserSidebar.tsx
│   ├── context/           # React Context providers
│   │   └── AuthContext.tsx
│   ├── pages/             # Page components
│   │   ├── admin/         # Admin panel pages
│   │   │   ├── Dashboard.tsx
│   │   │   ├── Users.tsx
│   │   │   ├── Movies.tsx
│   │   │   ├── Billing.tsx
│   │   │   ├── AddNewMovie.tsx
│   │   │   ├── AddNewMedia.tsx
│   │   │   └── ...
│   │   ├── user/          # User dashboard pages
│   │   │   ├── Profile.tsx
│   │   │   ├── Billing.tsx
│   │   │   ├── WatchHistory.tsx
│   │   │   ├── Devices.tsx
│   │   │   └── ...
│   │   ├── Home.tsx       # Landing page
│   │   ├── Browse.tsx     # Content discovery
│   │   ├── Login.tsx      # Authentication
│   │   ├── Register.tsx   # User registration
│   │   ├── MovieDetail.tsx # Movie details
│   │   ├── Player.tsx     # Video player
│   │   └── NotFound.tsx   # 404 page
│   ├── App.tsx            # Main application component
│   ├── main.tsx          # Application entry point
│   └── index.css         # Global styles
├── package.json          # Dependencies and scripts
├── tailwind.config.js    # Tailwind CSS configuration
├── vite.config.ts        # Vite configuration
└── tsconfig.json         # TypeScript configuration
```

## Features

### User Interface
- **Content Discovery**: Browse movies with filtering and search capabilities
- **Video Streaming**: High-quality video playback with HLS support
- **User Authentication**: Secure login and registration system
- **Responsive Design**: Mobile-first responsive layout
- **Watch History**: Track and manage viewing history
- **User Profile**: Personal account management
- **Subscription Management**: Billing and subscription handling

### Admin Interface
- **Dashboard Analytics**: Comprehensive statistics with charts
- **User Management**: Create, edit, and manage user accounts
- **Content Management**: Add and manage movies and media
- **Billing Oversight**: Monitor payments and invoices
- **System Administration**: Platform configuration and settings

### Technical Features
- **Type Safety**: Full TypeScript implementation
- **State Management**: React Context for global state
- **Route Protection**: Role-based access control
- **Error Handling**: Comprehensive error boundaries
- **Loading States**: Smooth loading indicators
- **Responsive Charts**: Interactive data visualization

## Installation

### Prerequisites
- Node.js 18.0 or higher
- npm or yarn package manager

### Setup

1. **Navigate to frontend directory**
   ```bash
   cd frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment configuration**
   ```bash
   cp .env.example .env
   ```
   Configure environment variables:
   ```env
   VITE_API_URL=http://localhost:8000
   VITE_TMDB_API_KEY=your_tmdb_api_key
   ```

4. **Start development server**
   ```bash
   npm run dev
   ```

   The application will be available at `http://localhost:3000`

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint for code quality

## API Integration

The frontend communicates with the backend API through axios HTTP client:

- **Base URL**: `/api/v1`
- **Authentication**: JWT token-based
- **Error Handling**: Centralized error responses
- **Loading States**: Request status management

### Key API Endpoints
- `/auth/login` - User authentication
- `/auth/register` - User registration
- `/movies` - Movie data and streaming
- `/admin/*` - Administrative operations
- `/user/*` - User-specific data

## Component Architecture

### Shared Components
- **Navbar**: Main navigation with user authentication
- **Footer**: Site footer with links and information
- **LoadingSpinner**: Reusable loading indicator
- **MovieCard**: Movie display component
- **StatCard**: Dashboard statistics display

### Page Components
- **Protected Routes**: Authentication-based access control
- **Role-based Components**: Admin vs. user interfaces
- **Error Boundaries**: Graceful error handling

## Styling

The application uses Tailwind CSS for styling:

- **Design System**: Consistent color palette and typography
- **Responsive Design**: Mobile-first approach
- **Dark Theme**: Modern dark UI design
- **Component Variants**: Flexible component styling
- **Custom Utilities**: Extended Tailwind configuration

## Authentication

Authentication is managed through React Context:

```typescript
const { user, login, logout, register } = useAuth();
```

- **JWT Storage**: Secure token management
- **Route Protection**: Automatic redirection
- **Role-based Access**: Admin vs. user permissions
- **Session Management**: Automatic token refresh

## Development Guidelines

### Code Style
- TypeScript for type safety
- ESLint for code quality
- Consistent naming conventions
- Component-based architecture

### File Organization
- Feature-based folder structure
- Separation of concerns
- Reusable component library
- Clear import/export patterns

### Performance
- Code splitting with React.lazy
- Optimized bundle sizes
- Efficient re-rendering
- Image optimization

## Production Build

To build for production:

```bash
npm run build
```

This creates optimized files in the `dist` directory:
- Minified JavaScript and CSS
- Static asset optimization
- Tree-shaking for smaller bundles
- Source maps for debugging

## Environment Configuration

### Development
```env
VITE_API_URL=http://localhost:8000
VITE_TMDB_API_KEY=your_development_key
```

### Production
```env
VITE_API_URL=https://your-api-domain.com
VITE_TMDB_API_KEY=your_production_key
```

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Contributing

1. Follow the established code style
2. Write TypeScript for all new components
3. Add proper error handling
4. Include responsive design considerations
5. Test on multiple browsers

## License

This project is part of the SHM Streaming platform under MIT License.

---

For backend setup and API documentation, see the main [project README](../README.md).