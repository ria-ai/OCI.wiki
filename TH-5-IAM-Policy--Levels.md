In Oracle Cloud IAM (Identity and Access Management), policies can be applied at different levels to control who can access what.
# IAM Policy Levels
## 1.Tenancy Level
Highest level.
Policy applies across the entire tenancy.
Example:
```
Allow group Developers to manage instances in tenancy
```
## 2. Compartment Level
Most commonly used.
Policy applies only to a specific compartment (project/folder).
Example:
```
Allow group Developers to manage instances in compartment Dev
```
## 3. Resource Level (via conditions)
Restricts access to specific resources or attributes.
Example:
```
Allow group Developers to use buckets in compartment Dev where target.bucket.name='app-data'
```
## Common IAM Components
Users → Individual accounts.
Groups → Collections of users.
Policies → Rules that grant permissions.
Compartments → Logical containers for resources.
Dynamic Groups → Groups of cloud resources (instances, functions, etc.).
