# Unity GitHub Actions Pipeline

Unity mobile CI/CD with GitHub Actions: build an iOS IPA in Unity DevOps, then upload it to App Store Connect from GitHub Actions.

Built by a solo Unity developer at Dream Arc Games to ship iOS builds without a Mac.

## How it works

1. **Unity DevOps** (Build Automation) pulls your Unity project from GitHub and builds the IPA on a cloud Mac.
2. You download the IPA and commit it to the `IOS_Builds/` folder using **Git LFS**.
3. A **GitHub Actions workflow** (`upload-testflight.yml`) takes the IPA name you enter and uploads that file to TestFlight with Apple's `xcrun altool` on a macOS runner.
4. Apple processes the build, and it shows up in your App Store Connect dashboard.

## Prerequisites

- A Unity project hosted on GitHub
- Unity DevOps (Build Automation) enabled for the project
- An Apple Developer account
- A distribution certificate exported as a `.p12` file, and the password you set for it
- An App Store (release) provisioning profile, a `.mobileprovision` file
- An app record in App Store Connect that uses the same bundle ID as your Unity project
- Git and [Git LFS](https://git-lfs.com) installed on your computer

## Repository layout

```
.
├── .github/
│   └── workflows/
│       └── upload-testflight.yml          # the upload workflow
├── IOS_Builds/                         # put your IPA files here (tracked with Git LFS)
├── docs/images/                       # README screenshots
└── README.md
```

## Setup

### Step 1: Link GitHub to Unity DevOps

1. Open your project in the Unity Dashboard and go to **DevOps**.
2. Connect your GitHub repository to Unity DevOps.

<!-- Add a screenshot here: docs/images/unity-devops-link-github.png -->

### Step 2: Set up Build Automation for iOS

Create an iOS build target and fill in these values:

| Field | What to enter |
| --- | --- |
| Bundle ID | The same bundle ID as your Unity project and your App Store Connect app |
| Credentials set | **Add new provisioning credentials (for release)** |
| Name | Any name, so you can reuse this set on other build targets |
| Mobile provision file | Your `.mobileprovision` file |
| p12 file | Your certificate `.p12` file |
| p12 password | The password you set when you exported the `.p12` file |

![Unity DevOps iOS credentials](docs/images/unity-devops-ios-credentials.png)

Use an App Store provisioning profile because this pipeline uploads to App Store Connect. Unity notes that builds made with an App Store profile can't be tested directly on your device.

### Step 3: Build the IPA

1. In the same build target, choose the **Xcode version** and the **macOS version** you want.
2. Start the build.
3. When it finishes, download the IPA.

### Step 4: Add the IPA to this repository with Git LFS

IPA files are large, so track them with Git LFS.

```bash
git lfs install
git lfs track "*.ipa"
git add .gitattributes
```

Create the `IOS_Builds` folder, put your IPA inside it, then commit and push:

```bash
git add IOS_Builds/
git commit -m "Add iOS build"
git push
```

### Step 5: Add your Apple credentials as GitHub secrets

1. Create an **app-specific password** for your Apple ID at [appleid.apple.com](https://appleid.apple.com) under Sign-In and Security. Do not use your main Apple ID password.
2. In your GitHub repository, go to **Settings → Secrets and variables → Actions**.
3. Add these repository secrets:

| Secret | Value |
| --- | --- |
| `APPLE_ID` | Your Apple ID email |
| `APP_SPECIFIC_PASSWORD` | The app-specific password you created |

The workflow reads these two secrets by name, so spell them exactly as shown.

### Step 6: Run the workflow

1. Open the **Actions** tab in your repository.
2. Select the upload workflow in the left list.
3. Click **Run workflow**.
4. Choose the branch (for example `main`).
5. In **IPA file name without .ipa**, enter the name of your IPA file. For `IOS_Builds/MyGame.ipa`, enter `MyGame`.
6. Click **Run workflow**.

![Run workflow in GitHub Actions](docs/images/github-run-workflow.png)

### Step 7: Wait for Apple to process the build

When the workflow finishes, Apple processes the upload. After processing, the build appears in your App Store Connect dashboard. Processing time varies.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Workflow can't find the IPA | The name you entered must match the file in `IOS_Builds/`, without `.ipa`. The folder name is `IOS_Builds` with an s. |
| IPA is only a few lines of text instead of the real file | Git LFS wasn't set up. Make sure `*.ipa` is tracked with `git lfs track "*.ipa"` before you commit the IPA. The workflow already checks out LFS files. |
| Apple rejects the login | Use an app-specific password, not your main Apple ID password, and check the secret names match your workflow. |
| Upload rejected for the bundle ID | The bundle ID in Unity DevOps must match the app in App Store Connect. |
| Upload rejected as a duplicate build | Increase the build number in Unity and build again. |
| Build can't be installed on a test device | App Store profile builds can't be tested directly on a device. |

## Security

- Never commit `.p12` files, `.mobileprovision` files, passwords or tokens to this repository.
- Keep all credentials in GitHub secrets or in the Unity DevOps credentials set.
- If a password or certificate is ever exposed, revoke it and create a new one.

## License

Add a license of your choice, for example MIT.
