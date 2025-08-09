# Scope:
This document serves as a reference for technical engineers using AWS SPEKEv1 (a customization of CPIXv2.1) who want to understand the gaps between SPEKEv1 and SPEKEv2 (a subgroup of CPIX2.3). 
There is lack of information publicly available for CPIX implementation.

# Baseline:
The user has the following SPEKEv1 flow set up and working.
`AWS MP <=(A)=> API GW (Lamba_Proxy) <=(B)=> Lambda <=(C)=> Content Key Server`


# Main features:
This is a sample implementation for AWS Elemental MEdiaPackage V1/V2 with SPEKEv2 Protocol.
The license server (ContentKeyServer). supports SPEKEv1 only.
The Overall flow is:
The lambda setup has following features.
1. KMS (For storing any Content Key Server Credentials)
2. VPC with static IP (that Content Key Server uses for AllowListing)
3. Lamba function can access teh KMS to set credentials
4. Lambda function will convert SPEKEv2 request to SPEKEv1 and pass to the Key Sever
5. The Lambda will convert the SPEKEv1 response to SPEKEv2 and return to the API GW