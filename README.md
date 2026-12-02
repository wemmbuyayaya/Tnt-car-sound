name: build
on: [push, workflow_dispatch]

jobs:
  build:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-java@v5
        with:
          java-version: '25'
          distribution: 'microsoft'
      - run: |
          for z in *.zip; do unzip -qo "$z"; done
          for d in */; do
            if [ -f "$d/gradlew" ]; then
              (cd "$d" && chmod +x gradlew && ./gradlew build)
            fi
          done
      - uses: actions/upload-artifact@v7
        with:
          name: mod-jar
          path: '*/build/libs/*.jar'
