# Service Account
A service account is a special kind of account used by an application or compute workload, rather than a person
- A service account is identified by its email address
- a service account can be attached to a Compute Engine VM
- The service account is used as the identity of the application
- the service account's roles control which resources the application can access.

Compared to User Account
- Service accounts do not have passwords, and cannot log in via browsers or cookies.
- Service accounts are associated with [public/private RSA key pairs](https://cloud.google.com/iam/docs/service-accounts#key-types) that are used for multiple purposes, such as signing data.
- You can let other users or service accounts impersonate (simulate) a service account.
