# Simple Mobile App

A modern React Native mobile application built with Expo that displays a searchable list of users with detailed profile views. Features a beautiful dark/light mode toggle for enhanced user experience.

## Features

- **User List**: Browse through a list of users fetched from JSONPlaceholder API
- **Search Functionality**: Real-time search to filter users by name
- **Profile Details**: View comprehensive user information including:
  - Contact information (email, phone, website)
  - Address details
  - Company information
- **Dark/Light Mode**: Seamless theme switching with persistent preferences
- **Modern UI**: Clean, professional design with smooth animations
- **Responsive**: Optimized for both iOS and Android devices

## Tech Stack

- **Framework**: React Native with Expo SDK 54
- **Navigation**: Expo Router v6
- **Language**: TypeScript
- **Icons**: Lucide React Native
- **Storage**: AsyncStorage for theme persistence
- **API**: JSONPlaceholder (placeholder user data)

## Prerequisites

Before running the app, ensure you have the following installed:

- Node.js (version 18 or higher)
- npm or yarn
- Expo Go app on your mobile device (for testing)


### Running on a physical device (need same Wi‑Fi, Windows PowerShell)

1. Ensure your phone and laptop are connected to the same Wi‑Fi network.
2. Install dependencies:
```bash
npm install
```
3. Set your machine's LAN IP so Metro is reachable from the phone (PowerShell):
```powershell
$env:REACT_NATIVE_PACKAGER_HOSTNAME="192.168.xx.xx"
```
4. Start Expo and clear the cache:
```bash
npx expo start -c
```
5. Open the Expo Go app on your phone and scan the QR code shown in the terminal/Metro page.

### Building for Production

#### Web Build
```bash
npm run build:web
```

#### Android APK Build

To build an APK file for Android:

1. First, install EAS CLI globally:
```bash
npm install -g eas-cli
```

2. Login to your Expo account:
```bash
eas login
```

3. Configure your build:
```bash
eas build:configure
```

4. Build the APK:
```bash
eas build --platform android --profile preview
```

5. Once the build is complete, you'll receive a download link for the APK file.

**Note**: Building native apps requires an Expo account (free to create).

## APK Download

**APK File Location**: After building, the APK will be available through EAS Build. To generate and share:

1. Run the build command above
2. Wait for the build to complete (takes 10-15 minutes)
3. Download the APK from the provided link
4. Upload to Google Drive or any cloud storage
5. Share the download link

**Google Drive Link**: https://drive.google.com/file/d/16RSzJmKfHwzzV10eItJ5HmjkilGpfpai/view?usp=sharing

## Project Structure

```
.
├── app/
│   ├── (tabs)/           # Tab-based navigation
│   │   ├── _layout.tsx   # Tab bar configuration
│   │   └── index.tsx     # User list screen
│   ├── profile.tsx       # User profile detail screen
│   └── _layout.tsx       # Root layout with theme provider
├── contexts/
│   └── ThemeContext.tsx  # Theme management context
├── types/
│   ├── user.ts           # User type definitions
│   └── env.d.ts          # Environment type definitions
├── hooks/
│   └── useFrameworkReady.ts
└── assets/
    └── images/           # App icons and images
```

## Theme System

The app includes a sophisticated theming system with:

- **Light Mode**: Clean, bright interface with sky blue accents
- **Dark Mode**: Elegant dark interface with cyan blue accents
- **Persistent Preference**: Your theme choice is saved and restored on app restart
- **System Integration**: Automatically detects your device's color scheme on first launch

### Theme Colors

#### Light Mode
- Background: #f8fafc
- Cards: #ffffff
- Primary: #0ea5e9 (Sky Blue)
- Text: #0f172a

#### Dark Mode
- Background: #0f172a
- Cards: #1e293b
- Primary: #38bdf8 (Cyan Blue)
- Text: #f1f5f9

## API Information

This app uses the free JSONPlaceholder API for demo user data:
- **Endpoint**: https://jsonplaceholder.typicode.com/users
- **Rate Limiting**: None
- **Documentation**: https://jsonplaceholder.typicode.com/

## Type Checking

Run TypeScript type checking:
```bash
npm run typecheck
```

## Linting

Run ESLint:
```bash
npm run lint
```

## Troubleshooting

### App not starting?
- Clear the cache: `npx expo start -c`
- Reinstall dependencies: `rm -rf node_modules && npm install`

### Theme not persisting?
- Check AsyncStorage permissions on your device
- Try clearing app data and relaunching

### Build failing?
- Ensure you're logged into Expo: `eas login`
- Check your internet connection
- Verify app.json configuration

