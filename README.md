# The BadBox

CrossFit PR Tracking App for iOS and Android.

## Overview

The BadBox is a mobile application designed to help CrossFit athletes track their personal records (PRs), monitor progress, and achieve their fitness goals. Built with React Native, this app provides a seamless experience across both iOS and Android platforms.

## Features

- **Track PRs**: Log your best lifts and workouts for all major CrossFit movements
- **History Timeline**: View your progress over time with detailed workout history
- **Exercise Library**: Comprehensive list of CrossFit exercises with form tips
- **Progress Analytics**: Visual charts and statistics to track your improvements
- **Workout Logging**: Record sets, reps, and weights for any workout
- **Favorites**: Quick access to frequently tracked exercises

## Supported Exercises

- Squats (Back, Front, Overhead)
- Deadlifts (Conventional, Sumo, Romanian)
- Bench Press
- Power Clean & Clean & Jerk
- Snatch
- Push Press & Jerk
- Box Jumps
- Wall Balls
- And more...

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- React Native CLI
- Xcode (for iOS development)
- Android Studio (for Android development)

### Installation

```bash
# Clone the repository
git clone https://github.com/the-cano/thebadbox.git
cd thebadbox

# Install dependencies
npm install

# Run on iOS
npm run ios

# Run on Android
npm run android
```

## Project Structure

```
thebadbox/
├── src/
│   ├── components/     # Reusable UI components
│   ├── screens/        # App screens and views
│   ├── navigation/     # Navigation configuration
│   ├── services/       # API and data services
│   ├── store/          # State management
│   └── utils/          # Helper functions
├── __tests__/          # Test files
├── assets/             # Images, fonts, icons
└── App.js              # Entry point
```

## Technologies

- **React Native** - Cross-platform mobile framework
- **TypeScript** - Type-safe JavaScript
- **Redux/Context API** - State management
- **AsyncStorage** - Local data persistence
- **Recharts/SVG** - Charts and visualizations

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is open source and available under the MIT License.
