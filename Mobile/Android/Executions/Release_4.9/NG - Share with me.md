### Share with me - Sharing NG

**Server(s):** oCIS 8.2.3<br>
**Device(s):** Xiaomi Redmi 13, Android 15<br>
**Execution date:** 02/12/2026<br>
**Tester:** jrecio<br>
**Context:** <br>


| Test name | Steps to execute | Expected result | Result | Comments |
|---|---|---|---|---|
| **List shares** |
| Shares tab lists incoming shares | 1. Log in to a oCIS account that has resources shared with it.<br>2. Tap the `Shares` tab. | The resources shared with the user are listed, each showing its name, size and the display name of the user who shared it. Check in both orientations. | P m15 t14 | FIXED: [BUG](https://github.com/owncloud/android/pull/5060#issuecomment-7551955456) |
| Hidden share | 1. In the web client, hide one of the shares received by the test user.<br>2. Open the `Shares` tab in the app and pull to refresh. | The hidden share is not listed; the remaining shares still are. Check in both orientations. | P m15 t14 | |
| Sync badge shown | 1. In the web client, enable sync on one share and leave another without it.<br>2. Open the `Shares` tab. | The synchronized share shows the sync badge next to the sharing badge and to the left of its size; the other share shows no sync badge.  Check in both orientations.| P m15 t14 | |
| Empty state  | 1. Log in with an account that has no shares received.<br>2. Open the `Shares` tab. | The `No shares` / `You are not collaborating`<br>`on other people's resources.` view is shown.  Check in both orientations.| P m15 t14| |
| **Operations** |
| Browse into a shared folder | 1. Open the `Shares` tab.<br> 2. Tap a shared folder. | The folder's contents are listed | P m15 t14 | |
| Back from a shared folder | 1. Browse into a shared folder from the `Shares` tab.<br> 2. Press back. | The `Shared with me` list is shown again, still on the `Shares` tab, with the toolbar titled `Shares`. | P m15 t14| |
| Download a shared file | 1. Open the `Shares` tab.<br>2. Tap a shared file. | The file is downloaded and previewed  | P m15 t14| |
| Add content to a folder with permissions| 1. Open the `Shares` tab.<br>2. Tap a shared folder that was shared with edit permission<br>3. Upload content | 2. FAB is displayed<br>3. Content upload (check in web) | P m15 t14| |
| Add content to a folder without permissions | 1. Open the `Shares` tab.<br>2. Tap a shared folder that was shared without edit permission, only view| FAB is not displayed because no permission to add| P m15 t14| |
| Edit file with permissions | 1. Open the `Shares` tab.<br>2. Open a file that was shared with edit permission with an external app<br>3. Modify the file and save it | Change is reflected in the app and upload in the uploads view (check in web)| P m15 t14 | |
| Edit file without permissions | 1. Open the `Shares` tab.<br>2. Open a file that was shared with view permission with an external app<br>3. Modify the file and save it | Change is not reflected in the app and upload failed in uploads view| P m15 t14 | |
| Set a shared file as available offline | 1. Open the `Shares` tab.<br>2. Open a shared file's three-dot menu.<br>3. Choose `Set as available offline`. | The file is downloaded, kept in sync and shows the available-offline indicator. Listed in offline tab | P m15 t14 | |
| Set a shared folder as available offline | 1. Open the `Shares` tab.<br>2. Open a shared folder's three-dot menu.<br>3. Choose `Set as available offline`. | The folder is marked available offline and its contents are synchronized. |P m15 t14 | |
| Unset a shared file as available offline | 1. Open the `Shares` tab.<br>2. Open a shared av. offline file's three-dot menu.<br>3. Choose `Unset as available offline`. | The file is downloaded, but it does not show the available-offline indicator. | P m15 t14 | |
| Unset a shared folder as available offline | 1. Open the `Shares` tab.<br>2. Open a shared av. offline folder's three-dot menu.<br>3. Choose `Unset as available offline`. | The folder's content is downloaded, but it does not show the available-offline indicator. | P m15 t14 | |
| Share panel offers only the permalink | 1. Open the `Shares` tab.<br> 2. Open an entry's three-dot menu and choose `Share`. | The panel shows the permalink button in the header; the `Share with people` and `Public links` sections are absent. | P m15 t14| FIXED: [BUG](https://github.com/owncloud/android/pull/5060#issuecomment-7556824086) |
| Open permalink | 1. Open the `Shares` tab.<br> 2. Open an entry's three-dot menu and choose `Share`.<br>3.Click on permalink, copy and open it | Permalink opens correctly | NA | Server BUG: [BUG](https://github.com/owncloud/android/pull/5060#issuecomment-7345301862) |
| Refresh - new share | 1. Open the `Shares` tab.<br> 2. From the web client, share a new resource with the user.<br> 3. Pull down on the list. | The new share appears in the list. | P m15 t14| |
| Refresh - no shares | 1. Open the `Shares` tab, where there is only one share<br> 2. From the web client, unshare it<br> 3. Pull down on the list. | No shares in the list, placeholder instead | P m15 t14| |
| Documents Provider folder opens without a prior tab visit | 1. Add a spaces-enabled account.<br> 2. From Files app, browse the account root.<br>3. Open `Shares`. | The `Shares` folder is listed and opens, showing the shares received by the user. | P m15 t14| |
| Documents Provider hides hidden shares | 1. Hide one received share in the web client.<br> 2. From Files app, open the account's `Shares` folder in the picker. | The hidden share is not listed; the others are. | P m15 t14| |
| Documents Provider operations unchanged | 1. From Files app, open a file inside the `Shares` folder, then download one and upload into a writable folder.<br>2. Try to create, rename or delete inside `Shares`. | Operations behave as before; create, rename and delete remain unavailable inside `Shares`, exactly as before this change. | P m15 t14| |
| **Migration** | One device |
| From latest | 1. Install latest version.<br>2. Add an account with shares (files or folders shared with the account owner)<br>3. Update to the current branch | Update is correct. `Shares` section includes all shares with the proper structure and information | P m15 | |
| **Errors** | 
| Download no-shared | 1. Click on the Shares tab<br>2. In the web client, unshare the item<br>3. Click on the item to download it | Not downloaded, a refresh removes the item | P m15 t14 | |
| Av. offline no-shared | 1. Click on the Shares tab<br>2. In the web client, unshare the item<br>3. Click on Set as available offline | `it was not found`| P m15 t14 | |
| No connection | 1. Click on the Shares tab<br>2. Remove connection from device<br>3. Pull to refresh | Error `device is not connected to a network`  | P m15 t14 | DONE: [IMPR](https://github.com/owncloud/android/pull/5060#issuecomment-7549551900)
| Server down | 1. Click on the Shares tab<br>2. Switch server down<br>3. Pull to refresh | Error `connecting to the server` | P m15 t14 | DONE: [IMPR](https://github.com/owncloud/android/pull/5060#issuecomment-7549551900) |
| **Accessibility** | One device |
| Talkback | 1. Enable Talkback<br>2. Navigate and browse through the Shares tab | Everything is correctly announced and actionable | P m15 | |
| Keyboard | 1. Attach a physical keyboard via Bluetooth<br>2. Navigate and browse through the Shares tab | All items are reachable and actionable | P m15 | |
