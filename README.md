# Rdv-prefecture-express
Application gratuite de surveillance des rendez-vous préfecture 
name: Construire application Android

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Recuperer le projet
        uses: actions/checkout@v4

      - name: Installer Java
        uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: '17'

      - name: Installer Android SDK
        uses: android-actions/setup-android@v3
        with:
          packages: |
            platform-tools
            platforms;android-35
            build-tools;35.0.0

      - name: Accepter licences Android
        run: yes | sdkmanager --licenses

      - name: Installer Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Extraire le projet
        run: unzip -o RDV_Prefecture_Express_Android_MVP_v2.zip -d appsrc

      - name: Construire APK
        run: |
          cd appsrc/RDV_Prefecture_Express_Android
          gradle assembleDebug

      - name: Recuperer APK
        uses: actions/upload-artifact@v4
        with:
          name: RDV-Prefecture-Express-debug-apk
          path: appsrc/RDV_Prefecture_Express_Android/app/build/outputs/apk/debug/app-debug.apk
          
