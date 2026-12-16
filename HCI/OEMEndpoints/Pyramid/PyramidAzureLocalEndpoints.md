# Pyramid Computer required endpoints for Azure Local deployments

This page provides an overview of the endpoints required for deploying and updating Azure Local using Pyramid Computer solutions. These URLs are maintained by Pyramid Computer GmbH. Please contact Pyramid Computer if these URLs need to be updated.

Each hardware vendor-provided [Solution Builder Extension (SBE)](https://learn.microsoft.com/en-us/azure/azure-local/update/solution-builder-extension) requires endpoints to allow discovery and download of SBE updates for the solution.

Refer to the [Microsoft Learn SBE documentation](https://learn.microsoft.com/en-us/azure/azure-local/update/solution-builder-extension?view=azloc-2611#identify-a-solution-builder-extension-update-for-your-hardware) to determine whether your solution supports an SBE and to review SBE release notes and other documentation.

## Pyramid Computer SBE

The Pyramid Computer Azure Local SBE currently covers the following hardware platforms:

- Pyramid Computer AKHET Performance 1UAZ6
- Pyramid Computer AKHET Performance 2UAZ6

Current SBE release information:

- **SBE package:** `SBE_PyramidComputer_AzureLocalServer_5.0.2611.5.zip`
- **SBE version:** `5.0.2611.5`
- **Release notes:** [Pyramid Computer Azure Local SBE release notes](https://pyramid-computer.com/wp-content/SBE/sbe_release_notes)

## Required endpoints

| Id | Endpoint Description | Endpoint URL | Port | Notes | Arc gateway support | Required for |
|---:|---|---|---:|---|---|---|
| 1 | SBE Discovery Manifest endpoint | `pyramid-computer.com/wp-content/SBE/SBE_Discovery_PyramidComputer.xml` | 443 | Direct URL to the Pyramid Computer SBE Discovery XML manifest. | No | Deployment & Post deployment |
| 2 | SBE Manifest redirection link | `aka.ms/AzureStackSBEUpdate/PyramidComputer` | 443 | Microsoft redirection to the Pyramid Computer SBE Discovery Manifest: `https://pyramid-computer.com/wp-content/SBE/SBE_Discovery_PyramidComputer.xml`. | No | Deployment & Post deployment |
| 3 | SBE package download endpoint | `pyramid-computer.com/wp-content/SBE/` | 443 | Base download endpoint configured in the Pyramid Computer SBE Discovery XML. The exact package URL for each release is defined by the corresponding Discovery XML entry. | No | Download Connector |
| 4 | SBE release notes | `pyramid-computer.com/wp-content/SBE/sbe_release_notes` | 443 | Provides release information for Pyramid Computer Azure Local SBE packages. Also serves as the customer-facing information location referenced by the SBE notification. | No | Deployment & Post deployment |

## Firewall considerations

Allow outbound HTTPS access (TCP 443) to the confirmed Pyramid Computer endpoints listed above. The SBE package download endpoint must be reachable by the Azure Local systems using the Download Connector.

Before using this page as a production firewall allowlist, Pyramid Computer must confirm the exact package download URL. Arc gateway support should also be confirmed for each endpoint.

Last updated: December 16, 2026
