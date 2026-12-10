# DentalLab public website

Static website only. Do not upload the Android source, APK, credentials, keystores, or real dental records.

## Publish
1. Create a new public repository `dentallab` under `Ezzyky`. Upload these website files to the root of `main`.
2. Settings > Pages > Deploy from a branch > main > /(root) > Save.
3. Expected URLs (not live until deployment):
   - https://ezzyky.github.io/dentallab/
   - https://ezzyky.github.io/dentallab/privacy.html
   - https://ezzyky.github.io/dentallab/terms.html
   - https://ezzyky.github.io/dentallab/delete-data.html
4. Review the draft policies. Add a dedicated private support contact. Verify the actual branding name (Android launcher currently says Mbarek denturiste).
5. Verify ownership through Search Console using the Google account associated with the OAuth project. Google may require top-private-domain verification; if the shared GitHub Pages domain is not accepted, use an owned domain.
6. Review Drive API Terms (https://developers.google.com/workspace/drive/api/terms). The backup of app/user content to Drive needs express prior written consent from Google. Do not publish OAuth to all users until this issue is resolved. Public website informational preview only.

The site uses no analytics, login or form. Content describes the uploaded build, not an independently verified security or legal certification.