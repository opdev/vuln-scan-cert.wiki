On a Central that has been provisioned on ACS CS using a Red Hat SSO Service Account, it is currently not possible to log into the Central UI (neither with the Service Account, nor with the associated Red Hat main account).

This scripts log into the Central with the Service Account credentials, add the "Red Hat SSO" authentication provider, and add a user (mgoerens@redhat.com in this example) with the Admin role.

Thus, it becomes possible to log into the Central UI with the Red Hat Account.

```
#!/bin/env python
# USAGE: export ROX_API_ENDPOINT="https://acs-d86nchine9es73aju6s0.acs.rhcloud.com" OCM_TOKEN=`ocm token`; ./add_user.py
# This is assuming you have login to ocm with the Service Account credentials first with `ocm login --client-id <> --client-secret <>`

import os

import requests

print("Authenticate")

ROX_ENDPOINT = os.getenv("ROX_ENDPOINT")
OCM_TOKEN = os.getenv("OCM_TOKEN")
payload = {"idToken": OCM_TOKEN}
response = requests.post(f"{ROX_ENDPOINT}/v1/auth/m2m/exchange", json=payload)
m2m_response = response.json()
ROX_API_TOKEN = m2m_response.get("accessToken")

if response.status_code != 200:
    print("Failed exchanching OIDC token. Machine to machine authentication may not be configured")
    response.raise_for_status()

print(f"ROX_API_TOKEN: {ROX_API_TOKEN}")

print("Get Auth Provider ID")
headers = {"Authorization": "Bearer " + ROX_API_TOKEN}
response = requests.get(f"{ROX_ENDPOINT}/v1/authProviders", headers=headers)
auth_providers = response.json()

auth_provider_id = None
for auth_provider in auth_providers.get("authProviders"):
    if auth_provider.get("name") == "Red Hat SSO":
        auth_provider_id = auth_provider.get("id")
        break

print(f"Auth provider ID: {auth_provider_id}")

print("POSTing new group")
headers = {"Authorization": "Bearer " + ROX_API_TOKEN}
payload = {
    "roleName": "Admin",
    "props": {
        "authProviderId": auth_provider_id,
        "key": "email",
        "value": "mgoerens@redhat.com", #### CHANGEME
        "id": "",
        "traits": {
            "mutabilityMode": "ALLOW_MUTATE",
            "visibility": "VISIBLE",
            "origin": "IMPERATIVE",
            "expiresAt": None,
        },
    },
}
response = requests.post(f"{ROX_ENDPOINT}/v1/groups", headers=headers, json=payload)
post_response = response.json()
print(post_response)


### TO DELETE GROUP: curl -X DELETE "${ROX_ENDPOINT}/v1/groups?authProviderId=b24d7872-1a98-5212-924d-19bcf84db211&id=io.stackrox.authz.group.031cc356-b4e9-4135-af72-8f122a396623" -H "Authorization: Bearer $ROX_API_TOKEN" | jq .
```