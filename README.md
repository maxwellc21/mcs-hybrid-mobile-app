# MCS Hybrid Mobile App

A hybrid mobile app version of the Mathematics and Computer Science program pamphlet.

## Features

- Program overview
- Specialisation streams
- Career pathways
- Recognised certification pathways
- PNG Digital Transformation alignment
- Mobile-first responsive design
- Capacitor-ready for Android and iOS packaging

## Run as Web App

```bash
npm install
npm run dev
```

Open the local URL shown in the terminal.

## Build for Production

```bash
npm run build
npm run preview
```

## Convert to Android App

Install Android Studio first, then run:

```bash
npm install
npm run build
npx cap add android
npx cap sync android
npx cap open android
```

From Android Studio, build the APK or Android App Bundle.

## Convert to iOS App

Requires macOS and Xcode:

```bash
npm install
npm run build
npx cap add ios
npx cap sync ios
npx cap open ios
```

## Suggested Customisation

- Replace the app name and icon with official university branding.
- Add DWU logo and faculty colours.
- Add contact details, admission requirements, and QR code to the program page.
