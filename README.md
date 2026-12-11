# Fake Dynamic Island

1. Create a new GitHub repo and upload everything in this folder (keep the .github folder).
2. Open the Actions tab -> "Build IPA" -> Run workflow.
3. When it finishes, download the `FakeIsland-ipa` artifact (contains FakeIsland.ipa).
4. The IPA is unsigned: install it with Sideloadly or AltStore using your Apple ID.

Or on a Mac: `brew install xcodegen && xcodegen generate`, open FakeIsland.xcodeproj, press Run.
