# Travis CI
Travis sollte kontinuierlich alle Branches im Projekt builden um mögliche Probleme direkt zu identifizieren.

## Status
[![Build Status](https://travis-ci.org/Hawai-AST/bicycle-tracking.svg)](https://travis-ci.org/Hawai-AST/bicycle-tracking)

## Build ablauf
Travis buildet, sobald vorhanden, das Projekt mit Gradle über folgende Tasks:
- Dependencies: gradle assemble
- Testing: gradle check

Falls sich der Gradle-wrapper im Project-Root befindet, wird dieser stattdessen genutzt.
Referenz: [Travis Docs](http://docs.travis-ci.com/user/languages/java/)