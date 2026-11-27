# Fastconnect : OCI to Azure

**Example:** Move an OCI application to Azure to reduce dependence on one cloud provider.

**Network:** For supported region pairs, OCI Interconnect for Azure uses OCI FastConnect and Azure ExpressRoute. Check that the exact region pair is supported and that VCN and VNet IP ranges do not overlap. If it is not available, assess a network provider or VPN. Connect on-premises to Azure or OCI only if application dependencies require it; these are separate network paths.

# Project phases

# 1. Discovery and cost approval

1. List OCI servers, databases, storage, application links, users, data size, data change rate, licenses, and support requirements.

2. Match each OCI service to an Azure service. Record changes needed for the operating system, database, application, identity, and       monitoring.

3. Estimate Azure compute, storage, network, licenses, support, migration tooling, and the cost of running OCI and Azure at the same time.

4. Get the application, security, finance, and business owners to approve the design and budget.

# 2. Architecture and landing zone

1. Design the Azure subscription and landing zone: user access, security rules, policies, logging, backup, monitoring, and support ownership.

2. Design the hub network and application spoke network(s). Plan address ranges, routes, DNS, firewall rules, and connections to on-premises systems.

3. Write down how long the application can be unavailable, how much data could be lost, and how the team will recover.

4. Review and approve the design before building.

# 3. Build and connect

1. Build the Azure landing zone, hub network, and application networks.

2. Create development, test, QA, UAT, and production resources in the planned order.

3. Set up the OCI-to-Azure connection using supported FastConnect and ExpressRoute regions, or the approved alternative.

4. Test routes, DNS, required ports, speed, security, and backup connectivity. Test on-premises access separately if needed.

# 4. Dev and test

1.The application and DBA teams deploy the application and database to the development/test environment.

2. Copy approved test data. Mask private or customer data before using it outside production.

3. Test sign-in, application functions, database queries, integrations, backups, alerts, and basic performance.

4. Fix issues before moving to QA.

# 5. QA

1. The application and DBA teams refresh the QA data and prepare a test version of the application.

2. QA tests the main user journeys, reports, failures, security, and performance.

3. Record defects, fix them, and repeat the failed tests. QA signs off when required tests pass.

# 6. UAT

1. Refresh UAT with business-approved data and deploy the release candidate.

2. Business users run their normal tasks and confirm results, reports, access, and integrations.

3. Record business approval. Do not schedule production cutover until UAT passes.

# 7. Production readiness

1. Build the production application and database in Azure with approved size, access, security, backup, monitoring, and support.

2. Take and verify backups of the OCI source. Confirm the migration copy is healthy and the Azure target is ready.

3. Rehearse the production steps and the return-to-OCI plan. Tell users and support teams about the change window.

4. Confirm the final data check, DNS/traffic change, owners, and stop conditions.

# 8. Cutover day

1. The change lead starts the call and confirms all owners are present.

2. Check the go/no-go list. Stop if a required owner is missing, a backup failed, the data copy has errors, or a key test failed.

3. Pause writes on OCI if required. Send the last data changes to Azure and confirm the copy is complete.

4. The DBA checks key records and application teams run agreed smoke tests.

5. The change lead gets business approval, starts the Azure production service, and switches DNS or user traffic to Azure.

6. Watch errors, user access, database health, and performance with all support teams.

# 9. Return to OCI if needed

For this OCI-to-Azure plan, the fallback is OCI. If Azure fails agreed checks, stop the cutover or point users back to OCI. If users have already changed data in Azure, agree how to copy or reconcile those changes before reopening OCI for writes. Do not allow both systems to accept writes at the same time.

# 10. Close the move

After business acceptance and the agreed support period, remove temporary network access, stop unused migration tools, and retire OCI resources only after data retention and owner approval.










