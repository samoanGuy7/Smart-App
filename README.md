# SMART Patient App

A patient-facing SMART on FHIR demo hosted on GitHub Pages. It displays a patient summary and can create a SMART Health Link from selected records.

## Start here

Open the [My Summary app](https://raustell01.github.io/FIHRAppRA/index.html).

1. Select **Sign in**. The app opens the SMART Health IT R4 sandbox.
2. Select a sample patient if prompted and authorize access if asked.
3. The browser returns to My Summary with the available patient records.

You can also start sign-in directly at [launch.html](https://raustell01.github.io/FIHRAppRA/launch.html).

## Sandbox settings

The app is configured in `launch.html` for a patient standalone launch against the SMART Health IT R4 sandbox. The sandbox address is constructed in the file, the client ID is `my_web_app`, and the redirect URI is `index.html`. The demo does not require a client secret or a separately registered app. Use a sandbox sample patient. No personal health system account is needed.

The sign-in request includes patient, allergy, condition, medication request, immunization, observation and coverage read scopes. Available records depend on the sample patient and permissions granted. The app also queries family history and procedures, which may be unavailable with the current scopes.

## Quick reviewer check

After signing in, expand **Allergies** and uncheck one available record. If a record is present, its checkbox should clear and **Select all records** should reflect the partial selection. If no allergies are listed, try another populated section or select a different sandbox patient.

For a hosting-only check, open [Health Check](https://raustell01.github.io/FIHRAppRA/health.html) and confirm that the page loads.

## Health link demo

**Create health link** builds the summary in the browser, encrypts it and uploads the encrypted file to the public [SHL demo service](https://api.vaxx.link). The app displays a QR code and viewer link. Use sandbox data for this demonstration. The [SMART Health Link viewer](https://viewer.tcpdev.org/) can open the generated link.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Home page, authorization return target, summary, record selection and health link creation |
| `launch.html` | Starts SMART patient authorization |
| `health.html` | Static hosting check |
| `.nojekyll` | Disables Jekyll processing on GitHub Pages |
| `README.md` | Setup and review instructions |

## Publish

Place the files in the repository root on `main`. In **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, then `main` and `/(root)`. Save and open the starting link above after deployment.

See [SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html) and [International Patient Summary](https://hl7.org/fhir/uv/ips/) for background.
