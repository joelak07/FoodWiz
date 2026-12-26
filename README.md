# FoodWiz

A React Native Android app for tracking your spending at the campus **FoodPark**. Set your starting balance, log what you eat from the built-in menu, and always know how much you have left and how much you can spend each day.

**Download:** see the [FoodWiz download page](https://joelak07.github.io/FoodWizApp/) (source: [FoodWizApp](https://github.com/joelak07/FoodWizApp))

<p align="center">
  <img src="https://raw.githubusercontent.com/joelak07/FoodWizApp/main/sc1.jpg" width="220" alt="FoodWiz screenshot 1" />
  <img src="https://raw.githubusercontent.com/joelak07/FoodWizApp/main/sc2.jpg" width="220" alt="FoodWiz screenshot 2" />
  <img src="https://raw.githubusercontent.com/joelak07/FoodWizApp/main/sc3.jpg" width="220" alt="FoodWiz screenshot 3" />
</p>

## Features

- **Balance tracking:** enter your name and starting balance once. Every order is deducted automatically.
- **Full FoodPark menu built in:** breakfast, lunch/dinner and snacks with prices. The meal time is picked automatically based on the time of day.
- **Custom items:** add food that isn't on the menu, with your own price.
- **Order history:** view what you ordered on any date.
- **Daily budget:** see the average amount you can spend per day, recalculated as you go.
- **Backdated entries:** log an order for a past date with the date picker.
- **Dark mode.**
- **In-app updates:** the app checks Firestore for a newer version and prompts you to download it.

All personal data (balance, orders) is stored on the device with AsyncStorage.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | React Native 0.73, TypeScript |
| Navigation | React Navigation (native stack) |
| Local storage | AsyncStorage |
| Remote config | Firebase Firestore (version checks / update prompt) |
| UI | NativeBase, Font Awesome, React Native SVG |

## Getting Started

### Prerequisites
- Node.js 18+
- Android Studio with an emulator or a connected Android device
- A complete [React Native environment setup](https://reactnative.dev/docs/set-up-your-environment)

### Run locally

```bash
git clone https://github.com/joelak07/FoodWiz.git
cd FoodWiz
npm install

# Start Metro
npm start

# In another terminal
npm run android
```

To use your own Firebase project, replace `android/app/google-services.json` with the file from your Firebase console.

## Project Structure

```
App.tsx                         # Navigation stack
android/app/src/
├── DB/                         # Menu data (breakfast, lunch/dinner, snacks)
└── screens/
    ├── OpeningScreen.tsx       # Splash
    ├── LoginScreen.tsx         # Name + starting balance
    ├── HomeScreen.tsx          # Add orders, balance, daily budget
    ├── History.tsx             # Orders by date
    ├── SettingsScreen.tsx      # Dark mode, reset, etc.
    ├── StatsScreen.tsx         # (coming soon)
    └── ThemeContext.js         # Dark mode provider
```

## Roadmap

- [ ] Spending statistics screen

## License

Licensed under the [MIT License](LICENSE).
