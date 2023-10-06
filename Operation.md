# Google Cloud's operations suite (formerly StackDriver)
Integrated monitoring, logging, and trace managed services for applications and systems running on Google Cloud and beyond (external apps, platforms, and services).
- Use cases: unified operation with AWS.
- Each GCP project can only be associated with one Stackdriver account
  - Workaround 1: set up one Stackdriver account per GCP project. 
  - Workaround 2: have a central Stackdriver account monitoring multiple GCP projects. Within one Stackdriver account, users would have access to the same dashboard and other resources

## [managed-prometheus](https://cloud.google.com/stackdriver/docs/managed-prometheus)