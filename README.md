# AkSpend Loop Sandbox

A standalone copy of the **public AkSpend landing website**, isolated from the Android app and the production GitHub repository. The interactive demos use sample data; no account, backend, or analytics setup is needed. This repo is not connected to Stitch Loop yet. See [SOURCE.txt](SOURCE.txt) for the upstream snapshot and [LICENSE](LICENSE) for licensing.

## Preview

Open `index.html` in a browser, or serve the root directory with `python3 -m http.server 8000` and go to `http://localhost:8000`. Try the sample SMS demo, the mobile layout, and the gallery's light/dark controls.

## Set up a separate GitHub repo

1. Unzip the archive. Create a new **private, empty** repository named `akspend-loop-sandbox` in your own GitHub account; no README or license initialization.
2. Upload the contents of this folder to that repository (not to `Expanse-Tracker`). Keep the HTML files and asset folders at the repo root.
3. In the study onboarding, grant Stitch Loop GitHub access to **only this repository**. Read the permissions requested before approving. No deployment, analytics, real transactions, or employer code are necessary for this first exercise.
4. If you accept a proposed change, review its diff and preview it on a narrow mobile viewport before merging. A change to this repository does not deploy the real AkSpend site.

## Example first goal

> Improve the usability of AkSpend's interactive website demo on mobile and with a keyboard. Inspect the current implementation for one evidenced problem and propose the smallest fix. If I approve the direction, open a PR on this sandbox repo with before/after evidence and keep the sample demo functional. Do not add tracking or change external links.

Use a clean browser profile or window for the study recording; keep email, notifications, passwords and any personal financial data out of view. The sandbox still contains reference links to the original public AkSpend project.
