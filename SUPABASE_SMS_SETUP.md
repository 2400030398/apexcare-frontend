# Supabase Auth and MSG91 SMS setup

The app uses Supabase Auth when configured and offers local demo role access otherwise. SMS is submitted to MSG91 by a JWT-protected Supabase Edge Function; provider credentials are never sent to the browser. Bills remain in the app's existing browser-local storage, while their summary is submitted by SMS when generated.

When Supabase environment variables are not configured, the login page offers local demo accounts:

| Role | Email | Password |
|---|---|---|
| Administrator | `admin@apexcare.com` | `apexcare` |
| Doctor | `priya.sharma@apexcare.com` | `apexcare` |
| Receptionist | `reception@apexcare.com` | `apexcare` |
| Patient | `rahul.kumar@email.com` | `apexcare` |

These are demo-only credentials and cannot send real SMS. Local demo sign-in is disabled once Supabase is configured.

## 1. Configure Supabase Auth

1. Create a Supabase project and copy `.env.example` to `.env`.
2. Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` from the project's API settings. These are public client settings; never put the service-role key or MSG91 auth key in `.env`.
3. Create each clinic account in Supabase Auth. Set each account's **app metadata** role to exactly one of `admin`, `doctor`, `receptionist`, or `patient`. Do not use user-editable metadata for roles. For patient and doctor accounts, use the same email address as their linked clinic record.
4. Add the user's display name as user metadata `name`. Configure Supabase's allowed redirect URLs for the app origin.

The role selector on sign-in is checked against trusted app metadata; selecting a role does not grant that role.

## 2. Configure MSG91

Create and activate two SMS Flow templates in MSG91 and obtain their Flow IDs:

- Patient message: `var1` is the patient's name; `var2` is the message body.
- Bill summary: `var1` is the patient's name, `var2` the bill ID, `var3` the total in INR, `var4` the bill date, and `var5` the payment status.

For Indian numbers, configure the sender ID and DLT entity/template details required by MSG91. The text and variable arrangement must match the approved templates. Do not include diagnoses or other sensitive clinical details in SMS. A provider acceptance response means the request was queued; actual delivery depends on MSG91 and the carrier.

## 3. Deploy the Edge Function

Install/use the Supabase CLI, log in, and link this folder to the project. Set the function secrets without committing them:

```powershell
supabase secrets set MSG91_AUTH_KEY="your-msg91-auth-key" MSG91_MESSAGE_FLOW_ID="message-flow-id" MSG91_BILL_FLOW_ID="bill-flow-id" APP_ORIGINS="http://localhost:5173,https://your-app.example"
supabase functions deploy send-patient-sms
```

Keep `APP_ORIGINS` limited to the exact app origins. For local Vite access at `127.0.0.1`, add that origin explicitly.

## Sending behavior

- Staff can send a short patient SMS from the patient profile. Only admin, doctor, and receptionist app roles may do this.
- Every patient message is addressed only to `8179390989`, regardless of the phone number on the patient's record. The automatic Edge Function enforces this destination; bill texts continue to use each patient's saved number.
- Creating a bill submits a bill summary immediately to the patient's saved Indian mobile number. If MSG91 rejects the request or the network/configuration fails, the bill remains created and the error is shown; the invoice page provides a retry action.
- Bill SMS is sent only after staff record the patient's SMS consent. Patient messages use the explicitly configured destination above rather than the patient's saved phone.
- Without Supabase configured, SMS actions report that sending is unavailable and do not navigate the browser or open a draft. With Supabase configured, messages are submitted to MSG91 by the Edge Function.
- Retrying or creating a bill again submits another SMS. MSG91 acceptance is not a delivery receipt.
- The SMS function requires a signed-in Supabase user with an authorized app-metadata role. Bill SMS numbers must be valid 10-digit Indian numbers (or `+91` numbers).
