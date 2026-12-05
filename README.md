name: SesMetin APK Derle

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Kaynak kodu al
        uses: actions/checkout@v4

      - name: Java 17 kur
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Android SDK kur
        uses: android-actions/setup-android@v3

      - name: Gradle 8.9 kur
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Projeyi aç ve APK oluştur
        run: |
          unzip -q SesMetin-source.zip -d build-source
          gradle -p build-source/SesMetin :app:assembleDebug

      - name: APK dosyasını sakla
        uses: actions/upload-artifact@v4
        with:
          name: SesMetin-debug-APK
          path: build-source/SesMetin/app/build/outputs/apk/debug/app-debug.apk
          if-no-files-found: error
          
