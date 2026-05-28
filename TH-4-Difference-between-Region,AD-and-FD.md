# Region
```
A Region is a geographic area containing Oracle data centers.

Examples:

Mumbai Region
Hyderabad Region
Singapore Region

Each region is independent from other regions.

Purpose:

keeps data near users,
helps with disaster recovery,
supports legal/data residency requirements.

Example:
If your app is hosted in Mumbai region and Mumbai has a major outage, you can use another region like Hyderabad.
```
# Availability Domain (AD)
```
An Availability Domain is one or more isolated data centers inside a region.

Each AD has:

separate power,
cooling,
network infrastructure.

Think of ADs as separate buildings inside the same city.

Example:
Mumbai Region may contain:

AD-1
AD-2
AD-3

Purpose:

high availability,
protection from data center failure.

If one AD fails, apps in another AD can still work.
```
# Fault Domain (FD)
```
A Fault Domain is a smaller isolation group inside an Availability Domain.

It separates:

hardware,
physical servers,
network switches.

Purpose:

protects against server/rack failures,
avoids maintenance affecting all systems together.

Usually each AD has:

FD-1
FD-2
FD-3
```
# Main Difference
```

Feature | Region | AD | FD
-- | -- | -- | --
Scope | Largest | Medium | Smallest
Isolation level | Geographic | Data center | Hardware/rack
Protects from | Regional outage | Data center outage | Server failure
Example | Mumbai | AD-1 | FD-2
```


