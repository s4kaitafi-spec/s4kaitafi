S4KAITAFI WEBSITE - REGISTRATION + ADMIN LOGIN

This package combines the existing public member registration form with an administrator login and member dashboard on the same website.

IMPORTANT DEPLOYMENT
1. In Netlify, open the existing S4KAITAFI site (the site currently published at https://sage-belekoy-58a6dd.netlify.app/).
2. Deploy the CONTENTS of the S4KAITAFI_Netlify folder as the new production deploy. Do not create a new site and do not deploy this over S4BMW.
3. The public registration form remains available. The Administrator access section appears below it.

ADMIN ACCESS
Use the existing Supabase Auth account:
Email: s4kaitafi@gmail.com
Use the private password already set in Supabase. Never share that password.

SECURITY
The website uses the S4KAITAFI Supabase project and its publishable key. Member data and passport images remain protected by Supabase Row Level Security. Only the authenticated admin email is permitted to read member records and passport objects. The passport bucket remains private; images are displayed through short-lived signed URLs.

Do not add a service_role or secret key to this website.
