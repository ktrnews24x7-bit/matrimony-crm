# Gowri Matrimony CRM — clickable prototype

## Run
Open `index.html` in a modern browser. No installation or coding is required.

## Included demo features
- Dashboard counts: today's, yesterday's, total leads, paid memberships
- Add/edit/search leads by name, phone, or lead number
- Click-to-call via the device's default dialer (`tel:` link)
- Schedule and complete simple follow-ups
- Convert a lead to a paid membership (demo confirmation only)
- Generate a local invoice and print it
- Configure points per paid membership
- Basic paid-profile matching/search
- Export locally stored demo data as JSON
- Responsive layout for desktop, tablet, and mobile

## Important limitations
This is a front-end prototype. Data is stored in the browser's local storage on that device.
It has no secure login, shared multi-user database, real payment gateway, server-side permissions,
real-time chat, automated weekly matching, or production-grade audit trail. Do not enter real
customer personal information or payment data. The "confirm payment" action is a demo-only
manual confirmation, not payment verification.

## Production next steps
1. Implement authenticated backend and PostgreSQL database.
2. Add branch/user roles and secure access controls.
3. Add server-side lead-to-membership conversion in a database transaction.
4. Integrate payment verification, invoice numbering, and GST/business details as required.
5. Add proper match criteria, weekly scheduled matching, and customer/agent chat.
6. Deploy with backups, monitoring, privacy controls, and audit logs.
