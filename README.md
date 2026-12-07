# OIS Visual

## Build an iOS IPA with GitHub Actions

1. Open the **Actions** tab in this repository.
2. Select **Build iOS IPA**.
3. Click **Run workflow** and confirm.
4. Open the completed workflow run and download the **ois-visual-unsigned-ipa** artifact.

The workflow runs on a GitHub-hosted macOS machine. The resulting IPA is unsigned. Installing it on a physical iPhone requires signing with an Apple Developer certificate and a matching provisioning profile. This workflow does not configure signing credentials.
