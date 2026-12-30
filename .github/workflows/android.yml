name: Build K.G26 Android APK

on:
workflow_dispatch:
push:
branches:
- main

jobs:
build:
runs-on: ubuntu-latest

env:  
  ANDROID_HOME: /usr/local/lib/android/sdk  

steps:  
  - name: Checkout code  
    uses: actions/checkout@v4  

  - name: Setup Java  
    uses: actions/setup-java@v4  
    with:  
      distribution: temurin  
      java-version: '17'  

  - name: Accept Android SDK licenses  
    run: |  
      yes | "$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager" --licenses || true  
      "$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager" "platform-tools"  

  - name: Build APK  
    run: |  
      GRADLEW="$(find . -type f -name gradlew -not -path './.github/*' | head -n 1)"  
      if [ -z "$GRADLEW" ]; then  
        echo "ERROR: Android Gradle project or gradlew not found"  
        exit 1  
      fi  
      PROJECT_DIR="$(dirname "$GRADLEW")"  
      cd "$PROJECT_DIR"  
      chmod +x ./gradlew  
      ./gradlew assembleDebug  

  - name: Upload APK  
    uses: actions/upload-artifact@v4  
    with:  
      name: K-G26-Android-APK  
      path: '**/build/outputs/apk/debug/*.apk'  
      if-no-files-found: error
