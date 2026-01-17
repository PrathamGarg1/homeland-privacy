# Privacy Policy Update Plan

## Goal Description
Add a Privacy Policy to the README.md file. This policy will clarify that while the application stores some user data (Saved Loans) locally on the device, it does not collect, transmit, or share any personal information with external servers.

## User Review Required
> [!NOTE]
> The app uses `AsyncStorage` to save loans locally. The privacy policy will reflect this local storage but confirm no external data collection.

## Proposed Changes
### Root
#### [MODIFY] [README.md](file:///Users/prathamgarg/Desktop/apps final/home/README.md)
- Add a "Privacy Policy" section at the end of the file.
- State:
    - **Local Data Storage:** "We store your saved loan calculations locally on your device to allow you to access them later. This data remains on your device and is not shared with us or any third parties."
    - **Data Collection:** "We do not check, collect, or store any personal user data on our servers."
    - **Analytics:** "We do not use any tracking or analytics services."

## Verification Plan
### Manual Verification
- Review the `README.md` file to ensure the text is accurate and free of typos.
- (Self-Check) Ensure the policy aligns with the code findings (`storage.ts` uses local storage, `firebase.ts` is initialized but no active data transmission logic found in core screens).
