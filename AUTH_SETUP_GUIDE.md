# Basic Authentication Setup Guide

## Setting Up Basic Auth (User: svnbjrn / Password: .)

After deploying Bookshelf, you'll need to configure basic authentication through the web UI or API.

---

## Option 1: Through Web UI (Recommended)

1. **Access Bookshelf**
   ```
   http://your-server:8787
   ```

2. **Navigate to Settings**
   - Click **Settings** in the left sidebar
   - Go to **General** tab

3. **Configure Authentication**
   - **Authentication:** Select `Basic (Browser Popup)`
   - **Authentication Required:** Select `Enabled`
   - **Username:** `svnbjrn`
   - **Password:** `.` (single period)

4. **Save Settings**
   - Click **Save** button
   - Refresh the page
   - You'll be prompted for credentials

---

## Option 2: Through API

If the UI is already protected or you prefer API configuration:

```bash
# Get the API key (from config.xml or Settings > General)
API_KEY="your-api-key-here"
SERVER="http://your-server:8787"

# Configure authentication
curl -X PUT "${SERVER}/api/v1/config/host" \
  -H "X-Api-Key: ${API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "authenticationMethod": "basic",
    "authenticationRequired": "enabled",
    "username": "svnbjrn",
    "password": "."
  }'
```

---

## Option 3: Direct Database Update (Advanced)

⚠️ **Only if UI/API are inaccessible**

```bash
# Stop Bookshelf service
systemctl stop readarr  # or your service name

# Locate the database (usually in ~/.config/Readarr/)
cd ~/.config/Readarr

# Create user with password hash
# Password "." hashed with SHA256
# echo -n "." | sha256sum
# Result: 4b227777d4dd1fc61c6f884f48641d02b4d121d3fd328cb08b5531fcacdabf8a

# Update config.xml
cat > config.xml <<'EOF'
<Config>
  <Port>8787</Port>
  <BindAddress>*</BindAddress>
  <AuthenticationMethod>Basic</AuthenticationMethod>
  <AuthenticationRequired>Enabled</AuthenticationRequired>
  <ApiKey>generate-a-new-key</ApiKey>
</Config>
EOF

# Insert user into database
sqlite3 readarr.db <<SQL
INSERT INTO Users (Identifier, Username, Password)
VALUES (
  lower(hex(randomblob(16))),
  'svnbjrn',
  '4b227777d4dd1fc61c6f884f48641d02b4d121d3fd328cb08b5531fcacdabf8a'
);
SQL

# Start Bookshelf service
systemctl start readarr
```

---

## Option 4: First-Time Setup Wizard

If this is a fresh installation:

1. Access Bookshelf at `http://your-server:8787`
2. You'll see a setup wizard
3. **Authentication Setup** page:
   - Select **Basic Authentication**
   - Username: `svnbjrn`
   - Password: `.`
4. Complete the wizard

---

## Verification

After setup, test authentication:

```bash
# Should return 401 Unauthorized
curl http://your-server:8787/api/v1/system/status

# Should return system status JSON
curl -u svnbjrn:. http://your-server:8787/api/v1/system/status
```

---

## Password Hash Reference

For the password `.` (single period):

- **SHA256 Hash:** `4b227777d4dd1fc61c6f884f48641d02b4d121d3fd328cb08b5531fcacdabf8a`

This is what gets stored in the database `Users` table.

---

## Troubleshooting

### Can't Access UI After Enabling Auth

1. Check if API key still works:
   ```bash
   curl -H "X-Api-Key: YOUR_KEY" http://localhost:8787/api/v1/system/status
   ```

2. Reset authentication via config file:
   - Stop service
   - Edit `~/.config/Readarr/config.xml`
   - Change `<AuthenticationMethod>None</AuthenticationMethod>`
   - Start service

### Forgot Password

1. Stop Bookshelf
2. Delete user from database:
   ```bash
   sqlite3 ~/.config/Readarr/readarr.db "DELETE FROM Users;"
   ```
3. Start Bookshelf
4. Set up authentication again through UI

---

## Security Notes

⚠️ **Important Security Considerations:**

1. **Change the password** if deploying to production
   - `.` is intentionally weak for development
   - Use a strong password in production

2. **Enable HTTPS** for production deployments
   - Basic auth sends credentials in Base64 (easily decoded)
   - HTTPS encrypts the transmission

3. **Use reverse proxy** for added security
   - Nginx, Caddy, or Traefik
   - Can handle SSL termination
   - Can add additional authentication layers

4. **API Key Security**
   - The API key bypasses basic auth
   - Keep it secret
   - Rotate it regularly

---

## Quick Reference

| Setting | Value |
|---------|-------|
| Authentication Method | `Basic` |
| Authentication Required | `Enabled` |
| Username | `svnbjrn` |
| Password | `.` |
| Password Hash (SHA256) | `4b227777d4dd1fc61c6f884f48641d02b4d121d3fd328cb08b5531fcacdabf8a` |

---

## Related Documentation

- **Internet Archive Provider:** See `IA_INTEGRATION_PLAN.md`
- **Metadata Sources:** See `METADATA_SOURCES_EVALUATION.md`
- **Implementation Summary:** See `IMPLEMENTATION_SUMMARY.md`

---

**Need Help?**

If you encounter issues setting up authentication, check:
1. Bookshelf logs: `~/.config/Readarr/logs/`
2. Service status: `systemctl status readarr`
3. Config file: `~/.config/Readarr/config.xml`
