# Nocrus Mobile Release

Build an Expo app and submit it to TestFlight or Google Play from your own
GitHub Actions workflow. Requires a licence from Nocrus
(licensing@nocrus.co.uk).

## Use

```yaml
jobs:
  ios:
    runs-on: macos-15
    permissions:
      id-token: write   # proves to the licensing service which organisation this run belongs to
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - uses: nocrusltd/mobile-release-action@v1
        with:
          licence-key: ${{ secrets.NOCRUS_LICENCE_KEY }}
          platform: ios
          submit: true
        env:
          EXPO_TOKEN: ${{ secrets.EXPO_TOKEN }}
          EXPO_APPLE_ID: ${{ secrets.EXPO_APPLE_ID }}
          EXPO_APPLE_APP_SPECIFIC_PASSWORD: ${{ secrets.EXPO_APPLE_APP_SPECIFIC_PASSWORD }}

  android:
    runs-on: ubuntu-24.04
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - uses: nocrusltd/mobile-release-action@v1
        with:
          licence-key: ${{ secrets.NOCRUS_LICENCE_KEY }}
          platform: android
          submit: true
        env:
          EXPO_TOKEN: ${{ secrets.EXPO_TOKEN }}
          GOOGLE_SERVICE_ACCOUNT_JSON: ${{ secrets.GOOGLE_SERVICE_ACCOUNT }}
```

Your project needs an `eas.json` with a build profile and, to submit, a
submit profile (`production` unless you set `profile`).

## Inputs

| Input | Default | |
| --- | --- | --- |
| `licence-key` | required | Your licence key, from an Actions secret. |
| `platform` | required | `ios` or `android`. |
| `profile` | `production` | The eas.json build and submit profile. |
| `submit` | `false` | Submit the build to TestFlight or Google Play. |
| `pre-build` | | A shell command to run before the native project is generated. |
| `working-directory` | `.` | The Expo project directory. |
| `output-dir` | `build` | Where the built file is written. |
| `eas-cli-version` | `tested` | `tested` installs the eas-cli version the tool was tested with. `latest`, a version, or empty (use the eas already installed) are also accepted. |
| `upload-artifact` | `true` | Upload the build as the artifact `<platform>-build`. |

Output: `artifact-path`, the built `.ipa`, `.aab` or `.apk`.

## What it does

1. Checks the secrets and settings the run will need before building, so a
   missing one fails in seconds.
2. For iOS, selects the Xcode version your `eas.json` build image names.
3. Generates the native project fresh and builds on your runner
   (`eas build --local`).
4. Submits to TestFlight or Google Play if `submit` is true.

For Android, set `submit.<profile>.android.serviceAccountKeyPath` in
`eas.json`; the key from `GOOGLE_SERVICE_ACCOUNT_JSON` is written there for
the submit step and removed afterwards.

For iOS, an App Store Connect API key can be used instead of an Apple ID and
app-specific password. Create a Team key with the App Manager role in App
Store Connect and set:

```yaml
        env:
          EXPO_TOKEN: ${{ secrets.EXPO_TOKEN }}
          ASC_API_KEY_P8: ${{ secrets.ASC_API_KEY_P8 }}   # the .p8 file's contents
          EXPO_ASC_KEY_ID: ${{ secrets.EXPO_ASC_KEY_ID }}
          EXPO_ASC_ISSUER_ID: ${{ secrets.EXPO_ASC_ISSUER_ID }}
```

The three are checked before anything is built. For the submit step only,
the key is written to a private temporary directory outside your project and
your submit profile in `eas.json` is given its path, ID and issuer;
`eas.json` is put back exactly as it was and the key removed afterwards. If
an app-specific password is also set, the key is used. An iOS submit needs
`submit.<profile>.ios.ascAppId` in `eas.json` either way, and that is checked
before the build too. This needs release tool 1.2.0 or later, which the
action fetches for you. A run that cannot reach the licensing service uses
the tool in the runner's cache instead (see below); if that is older than
1.2.0 the key is not used, and the run uses the app-specific password if one
is set or stops before building if not. The next run that reaches the
service replaces the cached tool.

## Your credentials and our service

Your Expo, Apple and Google credentials stay on your runner. They are passed
to Expo's `eas` command and are never sent to Nocrus.

Each run contacts `licensing.nocrus.co.uk` once, with your licence key and a
short-lived identity token GitHub issues for the run. That token names the
repository and organisation; it grants no access to your code. The service
returns a signed licence file and the release tool. The tool is signed by
Nocrus at release, and this action checks that signature against a key it
carries before running anything. Both are cached, so if
the service cannot be reached a run continues on a cached licence for up to
72 hours. The cached tool is checked against the same key first; a cache
saved by version 1.1.0 or earlier of this action cannot be checked, and is
replaced on the next run that reaches the service.

A licence covers one GitHub organisation and a set number of its
repositories. It works on github.com; GitHub Enterprise Server is not
supported.

## Licence

Commercial software. The standard terms are in [LICENCE-TERMS.md](LICENCE-TERMS.md);
your signed agreement with Nocrus prevails.

## Support

licensing@nocrus.co.uk
