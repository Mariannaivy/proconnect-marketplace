# ProConnect Marketplace

This is the updated working version of the ProConnect platform.

## Deployment Steps
1. Create a new GitHub repository (e.g. `proconnect-marketplace`) and upload these files.
   - Ensure `pages/` and `package.json` are at the repo root.
2. Connect the repo to Vercel.
3. Add Environment Variables in Vercel → Settings → Environment Variables:
   - NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_xxx
   - STRIPE_SECRET_KEY=sk_test_xxx
   - STRIPE_WEBHOOK_SECRET=whsec_xxx
   - NEXT_PUBLIC_APP_URL=https://your-vercel-app.vercel.app
4. Click "Deploy".

