# 🛠️ Setting Up Your Development Environment

## What We're Installing

Think of this like setting up a kitchen before cooking:
- 🔪 **Flutter SDK** - Your main tools (like knives and pans)
- 👨‍💻 **Code Editor** - Where you write code (like a recipe book)
- 📱 **Emulator/Simulator** - Test your app (like a test kitchen)

Don't worry! I'll walk you through everything step by step.

## ⏱️ Time Needed
- **First time setup**: 1-2 hours
- **Following these instructions**: 30-45 minutes

## 💻 System Requirements

### Minimum Requirements
- **Disk Space**: 3 GB (for Flutter, editor, and tools)
- **RAM**: 4 GB minimum (8 GB recommended)
- **Operating System**: 
  - Windows 10 or later
  - macOS 10.14 or later  
  - Linux (64-bit)

**Note:** Any modern computer from the last 5 years should work fine!

## 🎯 Choose Your Operating System

Click on your operating system:
- [Windows Setup](#windows-setup)
- [macOS Setup](#macos-setup)
- [Linux Setup](#linux-setup)

---

## 🪟 Windows Setup

### Step 1: Install Git

Git helps manage your code (you'll need it for Flutter).

1. Go to [git-scm.com](https://git-scm.com/download/win)
2. Download Git for Windows
3. Run the installer
4. Keep clicking "Next" (default settings are fine)
5. Click "Finish"

**Verify it works:**
```bash
# Open Command Prompt and type:
git --version
# Should show: git version 2.x.x
```

### Step 2: Download Flutter

1. Go to [flutter.dev](https://docs.flutter.dev/get-started/install/windows)
2. Click **"Download Flutter SDK"**
3. Extract the zip file to `C:\src\flutter`
   - Right-click the zip file
   - Choose "Extract All"
   - Choose `C:\src` as the location

**Your folder structure:**
```
C:\
└── src\
    └── flutter\
        ├── bin\
        ├── packages\
        └── ...
```

### Step 3: Add Flutter to PATH

This lets you use Flutter from anywhere.

1. Search for "Environment Variables" in Windows search
2. Click "Edit the system environment variables"
3. Click "Environment Variables" button
4. Under "User variables", find "Path"
5. Click "Edit"
6. Click "New"
7. Add: `C:\src\flutter\bin`
8. Click "OK" on all windows

**Verify it works:**
```bash
# Close and reopen Command Prompt, then type:
flutter --version
# Should show Flutter version info
```

### Step 4: Run Flutter Doctor

This checks if everything is set up correctly.

```bash
flutter doctor
```

**You'll see something like:**
```
Doctor summary (to see all details, run flutter doctor -v):
[✓] Flutter (Channel stable, 3.x.x)
[✗] Android toolchain - develop for Android devices
[✗] Chrome - develop for the web
[✗] Android Studio (not installed)
```

Don't worry about the ✗ marks! We'll fix them next.

### Step 5: Install Android Studio

This is needed to build Android apps.

1. Go to [developer.android.com/studio](https://developer.android.com/studio)
2. Download Android Studio
3. Run the installer
4. Choose "Standard" installation
5. Wait for downloads (this takes a while - get a coffee! ☕)

**During setup:**
- Accept all licenses
- Let it download Android SDK
- Install Android Virtual Device (AVD)

### Step 6: Configure Android Studio for Flutter

1. Open Android Studio
2. Go to "Plugins" (on welcome screen) or File → Settings → Plugins
3. Search for "Flutter"
4. Click "Install"
5. It will also ask to install "Dart" - click "Yes"
6. Restart Android Studio

### Step 7: Set Up an Emulator

An emulator is a fake phone on your computer for testing.

1. Open Android Studio
2. Click "More Actions" → "Virtual Device Manager"
3. Click "Create Virtual Device"
4. Choose "Pixel 5" (or any phone)
5. Click "Next"
6. Download a system image (choose the latest one with "x86")
7. Click "Next" → "Finish"

**Test your emulator:**
```bash
# In Command Prompt:
flutter emulators
# You should see your emulator listed

flutter emulators --launch <emulator_name>
# This opens the fake phone!
```

### Step 8: Install VS Code (Recommended Editor)

While Android Studio is powerful, VS Code is lighter and easier for beginners.

1. Go to [code.visualstudio.com](https://code.visualstudio.com/)
2. Download and install VS Code
3. Open VS Code
4. Click Extensions icon (or press `Ctrl+Shift+X`)
5. Search and install:
   - **Flutter** (by Dart Code)
   - **Dart** (by Dart Code)

### Step 9: Final Check

```bash
flutter doctor
```

**You should now see:**
```
[✓] Flutter (Channel stable)
[✓] Android toolchain
[✓] Chrome
[✓] VS Code (version X.X.X)
[✓] Connected device
```

🎉 **You're all set on Windows!**

---

## 🍎 macOS Setup

### Step 1: Install Xcode (for iOS apps)

1. Open App Store
2. Search for "Xcode"
3. Click "Get" then "Install"
4. Wait... (this takes 30-60 minutes - it's huge!)
5. Open Xcode once to agree to license
6. Wait for additional components to install

### Step 2: Install Xcode Command Line Tools

```bash
# Open Terminal and run:
sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
sudo xcodebuild -runFirstLaunch
```

### Step 3: Install CocoaPods

CocoaPods manages iOS dependencies.

```bash
# In Terminal:
sudo gem install cocoapods
```

### Step 4: Download Flutter

1. Go to [flutter.dev](https://docs.flutter.dev/get-started/install/macos)
2. Download Flutter SDK for macOS (Apple Silicon or Intel)
3. Extract the zip file
4. Move the `flutter` folder to your home directory

```bash
# In Terminal:
cd ~/Downloads
unzip flutter_macos_*.zip
mv flutter ~/ 
```

### Step 5: Add Flutter to PATH

```bash
# Open Terminal and run:
nano ~/.zshrc

# Add this line at the end:
export PATH="$PATH:$HOME/flutter/bin"

# Save: Press Ctrl+X, then Y, then Enter

# Reload:
source ~/.zshrc
```

**Verify:**
```bash
flutter --version
```

### Step 6: Run Flutter Doctor

```bash
flutter doctor
```

### Step 7: Install VS Code

1. Go to [code.visualstudio.com](https://code.visualstudio.com/)
2. Download for macOS
3. Move VS Code to Applications folder
4. Open VS Code
5. Install extensions:
   - Flutter
   - Dart

### Step 8: Set Up iOS Simulator

```bash
# Open iOS Simulator:
open -a Simulator

# Or from Xcode:
# Xcode → Open Developer Tool → Simulator
```

### Step 9: Install Android Studio (Optional - for Android)

Follow the same steps as Windows:
1. Download from [developer.android.com/studio](https://developer.android.com/studio)
2. Install
3. Install Flutter plugin
4. Set up Android emulator

### Step 10: Final Check

```bash
flutter doctor
```

🎉 **You're all set on macOS!**

---

## 🐧 Linux Setup

### Step 1: Install Required Tools

```bash
# Update package list
sudo apt update

# Install required tools
sudo apt install curl git unzip xz-utils zip libglu1-mesa
```

### Step 2: Download Flutter

```bash
# Download Flutter
cd ~/Downloads
wget https://storage.googleapis.com/flutter_infra_release/releases/stable/linux/flutter_linux_3.x.x-stable.tar.xz

# Extract
tar xf flutter_linux_*.tar.xz

# Move to home directory
mv flutter ~/
```

### Step 3: Add Flutter to PATH

```bash
# Edit bash profile
nano ~/.bashrc

# Add this line at the end:
export PATH="$PATH:$HOME/flutter/bin"

# Save and exit (Ctrl+X, then Y, then Enter)

# Reload
source ~/.bashrc
```

### Step 4: Run Flutter Doctor

```bash
flutter doctor
```

### Step 5: Install Android Studio

```bash
# Download from developer.android.com/studio
# Then run:
sudo snap install android-studio --classic
```

### Step 6: Install VS Code

```bash
sudo snap install code --classic
```

Then install Flutter and Dart extensions in VS Code.

🎉 **You're all set on Linux!**

---

## ✅ Verify Everything Works

Let's create a test project to make sure everything is working!

### Create Your First Project

```bash
# In Terminal/Command Prompt:
cd Desktop
flutter create hello_flutter
cd hello_flutter
```

### Run Your App

**Option 1: Using VS Code**
1. Open VS Code
2. Open the `hello_flutter` folder
3. Press `F5` (or Run → Start Debugging)
4. Choose your device (emulator or web)
5. Wait for the app to build and launch

**Option 2: Using Command Line**
```bash
# Make sure an emulator is running, then:
flutter run
```

**You should see:**
- A counter app
- Tap the + button
- Number increases!

🎉 **IT WORKS!** You just ran your first Flutter app!

## 🎨 Understanding Your Development Tools

### VS Code - Your Code Editor

```
VS Code Layout:
┌────────────────────────────────────┐
│  File  Edit  View  Terminal  Help │  ← Menu bar
├────┬───────────────────────────────┤
│    │  // Your code here            │
│ 📁 │  void main() {                │  ← Code editor
│ 📄 │    print('Hello');            │
│    │  }                            │
├────┴───────────────────────────────┤
│  > flutter run                     │  ← Terminal
└────────────────────────────────────┘
```

**Useful Shortcuts:**
- `Ctrl/Cmd + S` - Save file
- `Ctrl/Cmd + P` - Quick file search
- `F5` - Run app
- `Ctrl/Cmd + Shift + P` - Command palette
- `Ctrl/Cmd + /` - Comment line

### Emulator/Simulator

Your virtual phone for testing:
- Tap with your mouse
- Rotate with toolbar
- Press back button
- Test different screen sizes

### Hot Reload

While app is running:
1. Change some code
2. Press `r` in terminal (or save in VS Code)
3. See changes INSTANTLY! ⚡

## 🐛 Troubleshooting Common Issues

### "flutter: command not found"

**Solution:** PATH not set correctly
```bash
# Add to PATH again
# See "Add Flutter to PATH" section above
```

### "Unable to locate Android SDK"

**Solution:**
```bash
flutter config --android-sdk <path-to-android-sdk>

# Typical paths:
# Windows: C:\Users\<username>\AppData\Local\Android\Sdk
# macOS: ~/Library/Android/sdk
# Linux: ~/Android/Sdk
```

### "No devices available"

**Solutions:**
1. Start an emulator
2. Connect a physical device
3. Enable web: `flutter config --enable-web`

### "License agreement not accepted"

```bash
flutter doctor --android-licenses
# Type 'y' for all prompts
```

### "Xcode requires additional components" (macOS)

Just open Xcode and let it install what it needs.

## 🎯 Quick Command Reference

```bash
# Check installation
flutter doctor

# Create new project
flutter create my_app

# Run app
flutter run

# Run on specific device
flutter run -d chrome  # Web
flutter run -d <device_id>  # Specific device

# List devices
flutter devices

# List emulators
flutter emulators

# Clean project (fixes weird issues)
flutter clean

# Get packages
flutter pub get

# Check for updates
flutter upgrade
```

## 📱 Physical Device Setup

### Android Phone
1. Go to Settings → About Phone
2. Tap "Build Number" 7 times (enables Developer Mode)
3. Go to Settings → Developer Options
4. Enable "USB Debugging"
5. Connect phone via USB
6. Allow USB debugging on phone
7. Run: `flutter devices` (should see your phone!)

### iPhone (macOS only)
1. Connect iPhone via USB
2. Trust the computer on your iPhone
3. Open Xcode
4. Window → Devices and Simulators
5. Select your iPhone
6. Click "Use for Development"

## 🎯 What You Learned

✅ Installed Flutter SDK  
✅ Set up development environment  
✅ Installed code editor (VS Code)  
✅ Set up emulator/simulator  
✅ Ran your first Flutter app  
✅ Learned essential commands  

## 🚀 Ready for the Next Step?

Your development environment is ready! Now let's learn the Dart programming language.

👉 **[Continue to Lesson 3: Dart Basics - Variables](./03-dart-basics-variables.md)**

---

## 💡 Pro Tips

1. **Keep everything updated:**
   ```bash
   flutter upgrade
   ```

2. **When things break, try:**
   ```bash
   flutter clean
   flutter pub get
   ```

3. **Use the command palette** in VS Code:
   - `Ctrl/Cmd + Shift + P`
   - Type "Flutter"
   - See all Flutter commands!

4. **Save frequently** - Get used to pressing `Ctrl/Cmd + S`

5. **Read error messages** - They're usually helpful!

---

**Next Lesson:** [Dart Basics - Variables & Types](./03-dart-basics-variables.md) ⏱️ 30 min

**You're doing great!** 🎉
