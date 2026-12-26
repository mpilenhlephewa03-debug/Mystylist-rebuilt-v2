# My Hairstylist: rebuild plan

A mobile-first South African hairstylist marketplace, using Supabase.

## Users
- **Customer:** browses, requests bookings, cancels, reviews completed bookings.
- **Stylist:** applies on the site, manages styles, lengths, prices and open times, accepts or declines requests.
- **Owner:** approves, rejects or suspends stylists and moderates reviews.

## Pages
1. Home and stylist search
2. Stylist profile: style, length, time, request
3. Log in, sign up, password reset
4. Customer bookings
5. Stylist application and dashboard
6. Owner dashboard
7. Privacy notice (POPIA) and terms

## Supabase tables
profiles, stylist_profiles, stylist_private, styles (with per-length prices), open_slots, bookings, reviews.

## Rules
- Only approved stylists are public.
- A booking is a request until the stylist accepts it. No double booking.
- Applications are saved on the site, not sent to WhatsApp.
- Customers pay stylists directly.
- Never map private home addresses.
- Row Level Security on every table. No secret keys in this repository.

## Build order
1. Design and public pages with clearly marked sample data
2. Database and logins
3. Stylist applications and owner approval
4. Stylist dashboard
5. Calendar and bookings
6. Notifications and reviews
7. Testing, then launch
