SAKA — HTML/CSS/JS + Supabase (no PHP needed)
1. Supabase dashboard -> SQL Editor -> paste supabase.sql -> "Run and enable RLS".
2. Click "Connect" in your project, copy the Project URL and the publishable key into config.js.
3. Open index.html (double-click works), or host the folder on any static host (Vercel, Netlify, GitHub Pages).
4. Register a farmer account, then post products from the dashboard.
Tip: if registering says "check your email", either confirm the email or turn off "Confirm email"
in Supabase -> Authentication settings (Email provider) while testing.
Never put the secret / service_role key in config.js.
