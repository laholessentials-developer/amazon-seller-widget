# Amazon Seller Dashboard Widget - GitHub Pages

This repository hosts the OAuth callback page and marketing site for Amazon Seller Dashboard Widget iOS app.

## Files

- `index.html` - Main landing page
- `oauth/callback.html` - OAuth callback handler for Amazon authorization
- `.well-known/apple-app-site-association` - Apple Universal Links configuration
- `privacy-policy.html` - Privacy policy (required for App Store)
- `terms.html` - Terms of service (required for App Store)

## Setup Instructions

### 1. Enable GitHub Pages

1. Go to repository Settings
2. Click "Pages" in the left sidebar
3. Under "Source", select "Deploy from a branch"
4. Branch: **main** (or master)
5. Folder: **/ (root)**
6. Click Save

Your site will be live at: `https://laholessentials-developer.github.io/amazon-seller-widget/`

### 2. Update Apple App Site Association

Edit `.well-known/apple-app-site-association`:

Replace `TEAMID` with your Apple Developer Team ID (found in your Apple Developer account)
Replace `com.yourcompany.amazonsellerwidget` with your actual Bundle ID from Xcode

### 3. Configure in Amazon Developer Portal

Use this OAuth Redirect URI:
```
https://laholessentials-developer.github.io/amazon-seller-widget/oauth/callback
```

### 4. Configure in Xcode

1. Open your iOS project in Xcode
2. Select your target → Signing & Capabilities
3. Add "Associated Domains" capability
4. Add domain: `applinks:laholessentials-developer.github.io`
5. Update your URL scheme to handle the deep link

## OAuth Flow

1. User taps "Connect Amazon Account" in app
2. App opens Amazon authorization page
3. User authorizes the app
4. Amazon redirects to: `https://laholessentials-developer.github.io/amazon-seller-widget/oauth/callback?code=...`
5. The callback page automatically tries to open your app via Universal Link
6. App receives the authorization code and completes the flow

## Testing

Before publishing, test the OAuth flow:

1. Open Safari on your iPhone
2. Navigate to a test authorization URL
3. Complete authorization
4. Verify the callback page loads
5. Verify your app opens automatically

## Support

For questions, email: support@laholessentials.com

## License

© 2026 LAHOL Essentials. All rights reserved.
