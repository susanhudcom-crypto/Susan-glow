name: Build APK
on: workflow_dispatch
permissions:
  contents: read
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - name: Get source zip from Release
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          gh release download -R "$GITHUB_REPOSITORY" -p '*.zip'
          unzip -q ./*.zip -d src

      - uses: actions/setup-java@v5
        with:
          java-version: '21'
          distribution: temurin

      - uses: gradle/actions/setup-gradle@v4

      - name: Build
        run: |
          cd src/*/
          mkdir -p ~/.android ~/.gradle
          grep -o 'echo "MII[^"]*"' .github/workflows/build.yml | cut -d'"' -f2 | base64 -d > ~/.android/debug.keystore
          printf '%s\n' 'org.gradle.jvmargs=-Xmx4g' 'kotlin.daemon.jvmargs=-Xmx3g' > ~/.gradle/gradle.properties
          chmod +x gradlew
          ./gradlew assembleUniversalGmsRelease --no-configuration-cache -x lint

      - uses: actions/upload-artifact@v4
        with:
          name: BeatWave-apk
          path: src/*/app/build/outputs/apk/universalGms/release/*.apk
