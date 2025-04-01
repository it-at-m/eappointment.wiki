To access your local DDEV environment at `https://zms.ddev.site` **without SSL errors** on macOS, follow these steps:

---

#### ✅ Requirements

- macOS with [Homebrew](https://brew.sh) installed
- [`ddev`](https://ddev.readthedocs.io/en/stable/)
- [`mkcert`](https://github.com/FiloSottile/mkcert) – for generating trusted local certs

---

#### 📦 1. Install `mkcert` and its dependencies

```bash
brew install mkcert
brew install nss # optional, for Firefox support
mkcert -install
```

---

#### 🏗 2. Create the SSL directory (if it doesn’t exist)

```bash
mkdir -p ~/.ddev/global_config/ssl
```

---

#### 🔐 3. Generate SSL cert and key for your project domain

```bash
mkcert -cert-file ~/.ddev/global_config/ssl/zms.ddev.site.crt \
       -key-file ~/.ddev/global_config/ssl/zms.ddev.site.key \
       zms.ddev.site
```

---

#### 🛡 4. Trust the mkcert Root CA (required by macOS)

```bash
sudo security add-trusted-cert -d -r trustRoot \
      -k /Library/Keychains/System.keychain \
      "$(mkcert -CAROOT)/rootCA.pem"
```

> This step allows macOS to trust all certificates created by `mkcert`.

---

#### 🚀 5. Restart DDEV to pick up the new certificate

```bash
ddev restart
```

---

#### 🌍 6. Access the project securely

Now visit:

```
https://zms.ddev.site
```

Or access your API directly:

```
https://zms.ddev.site/terminvereinbarung/api/citizen/offices-and-services/
```

✅ You should **not see any SSL errors** in your browser.

---

#### 🦊 Firefox Users

To enable trusted certs in Firefox:

1. Visit `about:config`
2. Search: `security.enterprise_roots.enabled`
3. Set it to `true`
4. Restart Firefox

---

#### 🧪 Test with curl (optional)

```bash
curl -I https://zms.ddev.site
```

You should see a `200 OK` or redirect response **without SSL errors**.

---