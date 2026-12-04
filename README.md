# SignTools on Unraid (`ios-signer-unraid`)

Setup guide and Unraid Community Applications (CA) documentation for **[SignTools](https://github.com/SignTools/SignTools)** (formerly `ios-signer-service`) — a free, self-hosted platform to sign and OTA-install iOS apps without a computer.

> **Note (SignTools v3+):** Free Apple Developer accounts are no longer supported. You need a paid Apple Developer account ($99/year) or a valid signing certificate + provisioning profile.

---

## 1. Set Up a Builder

SignTools requires a macOS builder to perform official Apple code signing. Supported builders:

- **[GitHub Actions](https://github.com/SignTools/SignTools-CI)** *(recommended & easiest)*
- **[Semaphore CI](https://github.com/SignTools/SignTools-CI)**
- **[Self-hosted Mac](https://github.com/SignTools/SignTools-Builder)**

### GitHub Actions (Recommended)

1. Open [SignTools/SignTools-CI](https://github.com/SignTools/SignTools-CI) and click **Use this template** → create a **Private** repository (e.g. `SignTools-CI`).
2. Create a GitHub **Classic Personal Access Token** at `https://github.com/settings/tokens/new` with the **`workflow`** scope (GitHub will automatically include `repo`, which SignTools needs to push Actions secrets and dispatch `sign.yml`).
3. Save the token for `signer-cfg.yml` below.

---

## 2. Create Your Signing Profile

First, register your iPhone/iPad **UDID** in the [Apple Developer Portal → Devices](https://developer.apple.com/account/resources/devices/list) (plug your device into a Mac, open **Finder**, click the info line under the device name until UDID appears, and copy it).

### Export Your `.p12` Certificate (macOS)

1. Open **Keychain Access** → **Keychain Access → Certificate Assistant → Request a Certificate From a Certificate Authority…** → enter your email, select **Saved to disk**, and save the `.certSigningRequest`.
2. In the [Apple Developer Portal → Certificates](https://developer.apple.com/account/resources/certificates/list), click **`+`**:
   - Choose **Apple Distribution** for production entitlements (including Push Notifications).
   - *(Optional)* Create a second **Apple Development** certificate if you also need app debugging / JIT (`get-task-allow`) for emulators.
3. Upload your CSR, download the `.cer`, and double-click it to import it into your **login** keychain.
4. In **Keychain Access → login → My Certificates**, right-click the certificate (verify it shows the private key underneath) → **Export…** → save as **`cert.p12`** with a password.

### Place Profile Files on Unraid

Create a profile folder inside `/mnt/user/appdata/signtools/data/profiles/<profile_id>/` (e.g. `distribution`). Filenames must match **exactly**:

#### Option A — Developer Account *(Recommended for Paid Accounts)*

SignTools automatically registers explicit App IDs and provisioning profiles per app (enabling Push Notifications, App Groups, iCloud, Extensions, etc.):

```text
/mnt/user/appdata/signtools/
├── signer-cfg.yml
└── data/
    └── profiles/
        └── distribution/
            ├── cert.p12            # Exported Apple Distribution (or Development) certificate + private key
            ├── cert_pass.txt       # Password for cert.p12
            ├── name.txt            # Display name shown in the SignTools UI
            ├── account_name.txt    # Apple Developer account email
            └── account_pass.txt    # Apple Developer account password (2FA is prompted in the web UI)
```

> **Tip (Push Notifications):** When signing an app in the web UI under **Advanced**, checking **`Force original bundle ID`** (requires an **Apple Distribution** certificate) preserves the original bundle ID for push notifications—uninstall the App Store version of the app first so the bundle IDs don't collide.

#### Option B — Custom Provisioning Profile (`.mobileprovision`)

```text
/mnt/user/appdata/signtools/
├── signer-cfg.yml
└── data/
    └── profiles/
        └── my_profile/
            ├── cert.p12
            ├── cert_pass.txt
            ├── name.txt
            └── prov.mobileprovision
```

---

## 3. Configure `signer-cfg.yml` & Install on Unraid

1. Create `/mnt/user/appdata/signtools/signer-cfg.yml` **before** starting the container (if the file doesn't exist, Docker will create an empty directory instead of a file).
2. Enable at least **one** builder (`enable: true`)—SignTools will exit on startup if no builder is enabled:

```yaml
builder:
  # GitHub Actions (https://github.com/SignTools/SignTools-CI)
  github:
    enable: true
    repo_name: SignTools-CI
    org_name: YOUR_GITHUB_USERNAME
    workflow_file_name: sign.yml
    token: YOUR_GITHUB_TOKEN
    ref: master
  # Semaphore CI
  semaphore:
    enable: false
    project_name: YOUR_PROJECT_NAME
    org_name: YOUR_ORG_NAME
    token: YOUR_SEMAPHORE_TOKEN
    ref: refs/heads/master
    secret_name: ios-signer
  # Self-hosted Mac builder (https://github.com/SignTools/SignTools-Builder)
  selfhosted:
    enable: false
    url: http://192.168.1.133:8090
    key: SOME_SECRET_KEY

# Public HTTPS URL reachable by your builder and iOS devices
server_url: https://sign.example.com
# Reverse proxy handles TLS
redirect_https: false
save_dir: data
cleanup_interval_mins: 1
sign_timeout_mins: 30
# Leave disabled if protecting SignTools with VoidAuth or Authelia
basic_auth:
  enable: false
  username: "admin"
  password: "change-me"
```

3. Install **SignTools** from Unraid **Community Applications** (template: [`jakemoura/unraid-templates`](https://github.com/jakemoura/unraid-templates/blob/main/ios-signer-service/ios-signer-service.xml)).
   - Default paths for new installs: `/mnt/user/appdata/signtools/signer-cfg.yml` → `/signer-cfg.yml` and `/mnt/user/appdata/signtools/data` → `/data`. *(Existing installs using `/mnt/user/appdata/ios/` continue to work as-is.)*
   - If you use SWAG on a custom Docker network (e.g. `proxy`), set **Network Type** to `proxy` and you don't need to publish a host port.
4. Tighten permissions on your config and profile secrets:
   ```bash
   chmod 600 /mnt/user/appdata/signtools/signer-cfg.yml
   chmod 700 /mnt/user/appdata/signtools/data/profiles/*
   chmod 600 /mnt/user/appdata/signtools/data/profiles/*/*
   ```

> **Note:** SignTools scans `/data/profiles/` at startup. Restart the container after adding or modifying a signing profile.

---

## 4. Reverse Proxy & Authentication

SignTools **requires HTTPS** for iOS OTA installs and builder callbacks. Protect the web UI with forward-auth (VoidAuth or Authelia), while **bypassing auth** on the exact endpoints used by iOS `itunesstored` and your CI builder:

- `/apps/:id/(signed|tweaks|unsigned|install|manifest)` — iOS OTA manifest & IPA download
- `/js/` and `/vendor/` — static assets loaded by `/apps/:id/install`
- `/jobs` and `/jobs/*` — CI builder callbacks (protected by SignTools' own `workflowKeyAuth` bearer token)
- `/files/*` — tus resumable upload chunks

### Option A — SWAG + VoidAuth (`sign.subdomain.conf`)

Save as `/mnt/user/appdata/swag/nginx/proxy-confs/sign.subdomain.conf` (replace `signtools` if your container name differs), add `sign.yourdomain.com` in VoidAuth, and reload nginx (`docker exec swag nginx -t && docker exec swag nginx -s reload`):

> **Important:** Do **not** add extra `proxy_set_header Host` lines below `include /config/nginx/proxy.conf;` — SWAG's `proxy.conf` already sets `Host` and `X-Forwarded-Proto`, and duplicate `Host` headers will cause Go's HTTP server to return `400 Bad Request`.

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;

    server_name sign.*;

    include /config/nginx/ssl.conf;
    client_max_body_size 0;

    include /config/nginx/voidauth-server.conf;

    # Protected web UI & management endpoints
    location / {
        include /config/nginx/voidauth-location.conf;
        include /config/nginx/proxy.conf;
        include /config/nginx/resolver.conf;
        set $upstream_app signtools;
        set $upstream_port 8080;
        set $upstream_proto http;
        proxy_pass $upstream_proto://$upstream_app:$upstream_port;
    }

    # Protected SSE live updates stream
    location = /events {
        include /config/nginx/voidauth-location.conf;
        include /config/nginx/proxy.conf;
        include /config/nginx/resolver.conf;
        proxy_buffering off;
        proxy_cache off;
        set $upstream_app signtools;
        set $upstream_port 8080;
        set $upstream_proto http;
        proxy_pass $upstream_proto://$upstream_app:$upstream_port;
    }

    # Unprotected: iOS OTA install, manifest, and IPA/tweak downloads
    location ~ ^/apps/[^/]+/(signed|tweaks|unsigned|install|manifest)$ {
        include /config/nginx/proxy.conf;
        include /config/nginx/resolver.conf;
        set $upstream_app signtools;
        set $upstream_port 8080;
        set $upstream_proto http;
        proxy_pass $upstream_proto://$upstream_app:$upstream_port;
    }

    # Unprotected: static assets loaded by /apps/:id/install
    location ^~ /js/ {
        include /config/nginx/proxy.conf;
        include /config/nginx/resolver.conf;
        set $upstream_app signtools;
        set $upstream_port 8080;
        set $upstream_proto http;
        proxy_pass $upstream_proto://$upstream_app:$upstream_port;
    }

    location ^~ /vendor/ {
        include /config/nginx/proxy.conf;
        include /config/nginx/resolver.conf;
        set $upstream_app signtools;
        set $upstream_port 8080;
        set $upstream_proto http;
        proxy_pass $upstream_proto://$upstream_app:$upstream_port;
    }

    # Unprotected by VoidAuth: builder callbacks (protected by SignTools workflowKeyAuth)
    location = /jobs {
        include /config/nginx/proxy.conf;
        include /config/nginx/resolver.conf;
        set $upstream_app signtools;
        set $upstream_port 8080;
        set $upstream_proto http;
        proxy_pass $upstream_proto://$upstream_app:$upstream_port;
    }

    location ^~ /jobs/ {
        include /config/nginx/proxy.conf;
        include /config/nginx/resolver.conf;
        proxy_request_buffering off;
        set $upstream_app signtools;
        set $upstream_port 8080;
        set $upstream_proto http;
        proxy_pass $upstream_proto://$upstream_app:$upstream_port;
    }

    # Unprotected by VoidAuth: tus upload chunks
    location ^~ /files/ {
        include /config/nginx/proxy.conf;
        include /config/nginx/resolver.conf;
        proxy_request_buffering off;
        set $upstream_app signtools;
        set $upstream_port 8080;
        set $upstream_proto http;
        proxy_pass $upstream_proto://$upstream_app:$upstream_port;
    }
}
```

### Option B — Authelia Access Control Rules

```yaml
access_control:
  default_policy: deny
  rules:
    - domain: sign.example.com
      resources:
        - "^/apps/[^/]+/(signed|tweaks|unsigned|install|manifest)$"
        - "^/js/.*$"
        - "^/vendor/.*$"
        - "^/jobs$"
        - "^/jobs/.*$"
        - "^/files/.*$"
      policy: bypass
    - domain: sign.example.com
      subject:
        - "group:ios"
      policy: one_factor
```

---

## Support

- **SignTools app issues:** [SignTools/SignTools Issues](https://github.com/SignTools/SignTools/issues)
- **Unraid template issues:** Open an issue in this repo (Unraid only).
