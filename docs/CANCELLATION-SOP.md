# Convert Account Cancellation SOP

Denis approved this as the whole process on 2026-12-03. Verified on Charles Lewis.

Convert account cancellations only. Ads cancellations (Google or Facebook) are a separate process and are not covered. Ignore Service records named `Cancel/Pause Request - <Google|Facebook> Ads - ...`.

Account setup still does not advance the pipeline stage. Moving a Service to Completed is allowed only in C4 of this SOP (Denis 2026-12-03).

## Queue

HubSpot Service object `0-162`, Digital Pipeline `924868409`, QA stage `1416167285`.

Services are named `Cancel/Pause Convert Account - <Client Name>`.

The associated contact is found via the v4 associations from the Service to contacts: `GET /crm/v4/objects/0-162/{serviceId}/associations/contacts`.

## C1. Open the sub-account details

Browser, Rebel Convert agency level, signed in at https://app.rebelconvert.com.

1. Left menu **Sub-Accounts**. Search the sub-account and click its **name** to open the details panel.
2. The sub-account is usually named after the business (e.g. `New Dominion Mortgage`), so a full-name search can find nothing. Search the first or last name and confirm First/Last Name in **Basic Details**.
3. The list has a default date filter (last 30 days) that may need clearing.
4. Deep links can 404. Go through the root page.

## C2. Pause the sub-account

1. Top right **Actions** > **Pause Sub-Account**. Never **Delete**.
2. Check both boxes:
   - "I confirm that I have discussed this with my client and have authority to take this action"
   - "I understand and approve that this action will cancel all reselling add-on subscriptions ... without a refund."
3. Click **Pause Sub-Account**.
4. If the account has LC Phone numbers or A2P campaigns, a second step appears ("This sub-account has N number(s) and N A2P Campaign(s)..."):
   - Check the third box ("associated LC Phone Numbers and A2P Campaigns will be deleted and cannot be recovered").
   - Type `DELETE` in "Confirm by Typing DELETE Below".
   - Leave "Select a Date for Number Deletion" empty. Empty means immediate deletion.
   - Click **Pause Sub-Account**.
5. Verify the Sub-Accounts list shows a **Paused** badge. The detail page may stay stale until reload.

## C3. Uninstall the Closebot source

Browser, Closebot, https://app.closebot.com/settings/sources.

1. Left menu **Sources**. Search the sub-account.
2. The written step was the 3 dots on the row > **Uninstall source**. As of 2026-12-03 the UI has no 3-dot menu. Click the row to open the source page. **Uninstall Source** is red at the bottom of the left panel. Use whichever control is there.
3. In the **Remove Source** dialog, click **Continue with Uninstall**. That removes message and contact history, rebilling info, settings, and Job Flow Variables. It spins for about 25 seconds.
4. Verify a search returns "No data available".

## C4. HubSpot

1. Create a note with `hs_note_body` and `hs_timestamp` summarizing the pause, the phone/A2P deletion, and the Closebot removal (`POST /crm/v3/objects/notes`). Associate it to the Service record:

   `PUT /crm/v4/objects/notes/{id}/associations/default/0-162/{serviceId}`

2. Move the Service to stage Completed `1416167289` (`PATCH /crm/v3/objects/0-162/{serviceId}`, property `hs_pipeline_stage`). This is the one place a stage change is explicitly allowed (Denis 2026-12-03). The setup SOP's "never advance the stage" rule still applies to account setup.
3. On the associated contact, set `is_rebel_convert_launched_` (label **Convert Account Status**) to `Canceled` (`PATCH /crm/v3/objects/contacts/{contactId}`).
4. Verify all three: the note is on the Service, the Service stage is Completed `1416167289`, and the contact's Convert Account Status is `Canceled`.

## Verified example

Charles Lewis, service `610721543735`, sub-account New Dominion Mortgage `QyOSXZyUnOZhIGhrMpqD`, 4 numbers + 1 A2P deleted, Closebot `src_383ZX3T299R6JUBN` removed, note `122651862938`, contact `7307651`.
