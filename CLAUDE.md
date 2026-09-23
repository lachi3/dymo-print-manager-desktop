## Versioning
- We use SemVer: MAJOR.MINOR.PATCH
- Breaking API change → bump MAJOR, reset MINOR and PATCH to 0
- New feature, backwards compatible → bump MINOR, reset PATCH
- Bug fix only → bump PATCH
- The version lives in: package.json, src/version.ts, and android/app/build.gradle (versionName)
- Also increment the Android versionCode by 1 on every bump
- Add an entry to CHANGELOG.md under the new version with today's date
- Never bump the version unless I ask, or as part of /release