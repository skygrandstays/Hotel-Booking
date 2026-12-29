# Sky Grand Stays — Internal Staff Desk

Private hotel operations PWA for the owner, admin and authorised staff only. No customer booking portal or public registration.

## Features
- 20-room inventory (rooms 101–108, 201–208, 301–304)
- Booking creation, editing, room/date conflict checks, guest details and booking status
- Payment entries and collection history
- Supabase email/password authentication and role-aware UI
- Realtime updates across authorised devices
- Installable PWA for Android and desktop

## Supabase project
Project URL: https://bnsoooociqrzvpyzrlig.supabase.co
The app uses the Supabase publishable key in its frontend. This key is designed for client use; database security depends on RLS policies.

## First admin setup
1. In Supabase Dashboard → Authentication → Users, create an owner user with email/password.
2. Copy that user's UUID.
3. In SQL Editor run (replace values):
   `insert into public.staff_profiles(user_id,full_name,role) values ('USER-UUID','Hotel Admin','admin');`
4. Add staff users in Authentication → Users, then insert their profiles with role 'staff'.
5. Disable public sign-ups in Authentication settings. Do not distribute owner credentials.
6. Ensure the project has run the migrations `normalized_staff_hotel_operations` and `align_room_inventory_with_original_calendar`.

## Deployment
GitHub Pages: Settings → Pages → Deploy from branch → main / root. Wait for the HTTPS URL.
PWA Builder: enter the deployed HTTPS URL. Install on Android from Chrome using Install app.

## Security and operational notes
- Do not store Aadhaar scans or unnecessary identity documents in this app. Limit ID-number collection to what your lawful hotel process requires.
- Admin can delete bookings; staff can create/update bookings and add payments. RLS is enforced in Supabase.
- Booking overlap is checked in the UI. For high-concurrency front-desk usage, move conflict checking to a PostgreSQL exclusion constraint/transaction RPC before production use.
- Take regular Supabase backups. Free-tier services have usage and inactivity limits; check the Supabase dashboard for current quotas.
