# Code Signing Policy

Free code signing provided by SignPath.io, certificate by SignPath Foundation.

## Project Integrity

Shepit is committed to software integrity and security. To ensure that our users receive authentic and untampered binaries, we use SignPath Foundation's free code signing service for our open-source releases.

## Signing Process

1. **Automated Builds**: All release binaries are built using GitHub Actions in a transparent and reproducible manner.
2. **Review and Approval**: Each release is manually reviewed and approved by a project maintainer on the SignPath platform before the signing key (stored in a secure Cloud HSM) is accessed.
3. **Verification**: Users can verify the digital signature of the downloaded binaries to ensure they have not been modified since the build process.

## Team Security

- All project maintainers with access to the signing process are required to use Multi-Factor Authentication (MFA).
- The project follows security best practices to prevent the inclusion of malicious code.
