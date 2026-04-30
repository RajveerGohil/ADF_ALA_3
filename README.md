# Smart Student Notes 

A modern, fast, and beautiful Flutter application designed for students to manage their academic notes locally. Built with performance and aesthetics in mind, using Hive for persistent storage.

##  Features

- **Full CRUD Operations**: Create, Read, Update, and Delete notes.
- **Local Persistence**: Data remains safe on your device even after restarting the app.
- **Modern UI/UX**: Dark-themed elegant design with a premium color palette.
- **Smooth Animations**: Transitions and state changes are animated for a better user experience.
- **Empty State UI**: Informative screen when no notes are present.
- **Confirmation Dialogs**: Prevents accidental deletion of important notes.
- **Splash Screen**: Professional entry point with branding.

##  Design Palette

| Color | Hex Code | Usage |
|-------|----------|-------|
| Dark Gray | `#FFDCDC` | Background |
| Charcoal | `#FFF2EB` | Cards & AppBar |
| Muted Tan | `##FFE8CD` | Primary Accents |
| Beige | `#FFD6BA` | Text & Highlights |

##  Tech Stack

- **Framework**: [Flutter](https://flutter.dev)
- **Database**: [Hive](https://pub.dev/packages/hive) (NoSQL)
- **State Management**: `setState` (Optimized for simplicity)
- **Formatting**: `intl` for date formatting
- **Icons**: Material Design Icons

##  Project Structure

```
lib/
 ├── main.dart             # App entry point & Theme configuration
 ├── models/               # Data models (Note)
 ├── screens/              # UI Screens (Home, Splash)
 ├── services/             # Logic & Database interactions (Hive)
 └── widgets/              # Reusable UI components (NoteCard, EmptyState)
```

##  How to Run

1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/smart_notes_app.git
   ```

2. **Navigate to the project directory**:
   ```bash
   cd smart_notes_app
   ```

3. **Install dependencies**:
   ```bash
   flutter pub get
   ```

4. **Run the app**:
   ```bash
   flutter run
   ```

##  Screenshots

###  Home Screen
<img width="960" height="511" alt="image" src="https://github.com/user-attachments/assets/a6168f36-beed-4b11-8d6c-6e4628c7e5cc" />

<img width="959" height="511" alt="image" src="https://github.com/user-attachments/assets/52470b03-0b44-45ab-bbc9-7e2be3d4a1f0" />

<img width="960" height="511" alt="image" src="https://github.com/user-attachments/assets/d3c2e759-61dd-43c1-9e2e-c392533334da" />

<img width="960" height="509" alt="image" src="https://github.com/user-attachments/assets/012d32c1-cff4-4208-967f-247b55216944" />

##Video 
Drive Link:- https://drive.google.com/drive/folders/1jM1XLcRlmYNk_Zl7NfP1eeOtXXDMJq5L?usp=sharing



##  Automated Screenshots

This project uses Flutter `integration_test` to automatically capture UI screenshots.

### How to run screenshot automation:

1. Ensure an Android Emulator or iOS Simulator is running.
2. Run the following command:
   ```bash
   flutter drive --driver=test_driver/screenshot_driver.dart --target=integration_test/app_test.dart
   ```

---
Developed with  for students.
