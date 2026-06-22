# Identity-Federation-between-Okta-and-Azure
Identity Federation between Okta and Azure

This architecture perfectly mirrors real-world enterprise scenarios like Mergers, Acquisitions, B2B Partner Federation, where users must log into a target ecosystem using their existing corporate credentials without creating duplicate accounts.

[ User ] ---> (1) Types Email in Okta ---> (2) Okta Routes via Domain to Entra ID
   ^                                                                 |
   |                                                                 v
   +-------- (4) Logged into Okta Hub <--- (3) Returns SAML Assertion Token

### Phase 1: Configure Federation (Step-by-Step)

We will use **SAML 2.0** to federate Okta and Entra ID.

### Step 1: Create the Enterprise Application in Entra ID

1. Log into the **Microsoft Entra Admin Center** (`entra.microsoft.com`).
2. Navigate to **Identity** > **Applications** > **Enterprise applications** > **New application**.
3. Click **Create your own application**. Name it `Okta Inbound Federation` and select *Integrate any other application you don't find in the gallery (Non-gallery)*. Click **Create**.
4. Under **Manage**, select **Users and groups** and assign at least one test user (e.g., Kobe Bryant) to this app.

### Step 2: Set up the Identity Provider in Okta

1. Switch to your **Okta Admin Console**.
2. Go to **Security** > **Identity Providers**.
3. Click **Add Identity Provider** and select **SAML 2.0 IdP**.
4. Name it `Entra ID IdP`.
5. Keep this window open; you need to grab two values from here to give to Entra ID:
* **Assertion Consumer Service (ACS) URL**
* **Audience URI (Entity ID)**
Make Microsoft Entra ID an Identity Provider


### Step 3: Configure SAML in Entra ID

1. Go back to your Entra ID application and click **Single sign-on** > **SAML**.
2. Edit the **Basic SAML Configuration** box:
* **Identifier (Entity ID):** Paste the *Audience URI* from Okta.
* **Reply URL (Assertion Consumer Service URL):** Paste the *ACS URL* from Okta.
* Click **Save**.
3. Scroll down to **SAML Certificates** and download the **Certificate (Base64)**.
4. Scroll down to **Set up Okta Inbound Federation** and copy the **Login URL**.

### Step 4: Complete the Okta Configuration

1. Go back to your Okta IdP setup screen.
2. **IdP Single Sign-On URL:** Paste the *Login URL* you just copied from Entra ID.
3. **IdP Signature Certificate:** Upload the `.cer` file you downloaded from Entra ID.
4. **SAML User Match / JIT provisioning:** Configure how Okta matches the incoming Entra ID user. Set *IdP Username* to `idpuser.subjectNameId` and match it against Okta's `Username`.
5. Select **Update attributes on login (Just-In-Time provisioning)**. This ensures that if the user doesn't exist in Okta yet, Okta will automatically create their profile on their first successful login.
6. Click **Finish**.

---

### Phase 2: Create the Target Application & Test

To make the lab realistic, let's create a simulated application inside Okta that the Entra ID user is ultimately trying to reach.

1. In Okta, go to **Applications** > **Applications** > **Browse App Catalog**.
2. Search for and add **"Bookmark App"** (a perfect dummy app for labs).
3. Name it `Corporate Intranet Portal`, give it a dummy URL (like `[https://example.com](https://example.com)`), and assign it to "Everyone".
4. Go back to **Security** > **Identity Providers**, click the gear icon next to your Entra ID provider, and copy the **IdP Routing Rule** or **IdP Initiated SSO URL**.

## Phase 3: The Verification

1. Open a fresh **Incognito/Private** browser window.
2. Paste the Okta IdP-Initiated SSO URL (or go to your Okta user dashboard).
3. You should be instantly redirected to the **Microsoft Entra ID login page**.
4. Log in using your Entra ID test user credentials (e.g., `kobebryant@sajemaph.onmicrosoft.com`).
5. Upon successful authentication, Microsoft will securely pass you back to Okta. Okta will provision your user dynamically (JIT) and drop you directly onto the Okta dashboard where you can see and click the `Corporate Intranet Portal` app.
