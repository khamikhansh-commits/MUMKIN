[README.md](https://github.com/user-attachments/files/36339127/README.md)
# MÜMKIN
YouthEra prototype for grades 9–11 in Oral, Kazakhstan. Static HTML/CSS/JS, no dependencies.

## Run
Open index.html or deploy this folder to Netlify Drop / GitHub Pages. Guest matching works immediately.

## Cloud accounts
1. Create a Supabase project. In SQL Editor run setup.sql once.
2. Authentication > Providers > Email: enable email signups, disable Confirm email for this prototype. The UI uses a synthetic email alias for username login; password recovery is not available. If the provider rejects .invalid aliases, use a domain you control in index.html instead. Do not use real third-party email addresses.
3. Put Project URL and public anon (legacy JWT) key in config.js. Never use service_role or secret keys.
4. Deploy again. Register, save profile, log in on another device, verify saved results. Test with two accounts and confirm RLS isolation. No live backend was provisioned by the author.
5. Optional: set testPhone to a consenting local adult mentor's WhatsApp number, digits only, country code included. All messages then explicitly marked TEST. Public organization numbers in the cards are sourced but WhatsApp availability and participation are unconfirmed. Do not present proposed activities as agreed events.

## Metric
Count of contact buttons clicked (not sent messages). SQL: select count(*) from public.contact_events; Baseline and target must be measured by the team; clicks can be repeated and are not proof of delivery. For the jury, observe actual sent requests in consented tests and report separately. Anonymous logging is susceptible to spam; not production analytics.

## Privacy
No phone, surname, address or IIN requested. Nickname optional. Passwords handled by Supabase Auth. Do not include minors' personal information in messages. Meet only with appropriate adult supervision. Prototype has no password recovery, account deletion UI or production abuse controls.
