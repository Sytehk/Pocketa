<p align="center"><img src="src/assets/image/logo/light_logo.png" alt="Pocketa" width="280"></p>

# Pocketa

Pocketa is a mobile wallet app for sending, receiving and managing money and crypto from one place.

## Features

- **Wallet:** balances for multiple currencies and a full transaction history.
- **Money transfers:** send money, request money, deposit and withdraw.
- **Crypto:** send and receive crypto coins and tokens.
- **Payments:** pay merchants and scan QR codes to pay.
- **Currency exchange:** convert between currencies inside the app.
- **Account:** sign up, sign in, password reset, profile with a personal QR code, and settings.
- **Languages and themes:** English, Arabic, Spanish, French, Portuguese, Russian, Turkish and Chinese, with light and dark themes.

## Tech stack

- React Native 0.74 and React 18
- Redux Toolkit for state
- React Navigation

## Running the app

Set up your machine for React Native first (Node, JDK and Android Studio, or Xcode for iOS).

Copy `.env.example` to `.env` and set `BASE_URL` and `BASE_URL_VERSION` to your backend's address.

```bash
yarn install
yarn start
yarn android
```

For iOS, install the pods in the `ios` folder and run `yarn ios`.

## Author

Built by [AceNetics](https://acenetics.dev).
