# Identity-Federation-between-Okta-and-Azure
Identity Federation between Okta and Azure

This architecture perfectly mirrors real-world enterprise scenarios like Mergers, Acquisitions, B2B Partner Federation, where users must log into a target ecosystem using their existing corporate credentials without creating duplicate accounts.

[ User ] ---> (1) Types Email in Okta ---> (2) Okta Routes via Domain to Entra ID
   ^                                                                 |
   |                                                                 v
   +-------- (4) Logged into Okta Hub <--- (3) Returns SAML Assertion Token
