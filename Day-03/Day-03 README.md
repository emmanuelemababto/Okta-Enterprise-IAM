# Day 03 | Okta SSO Integration

## Project Overview

This project demonstrates Single Sign-On (SSO) using Okta as the Identity Provider (IdP). I integrated a Spring Boot sample application and attempted a Zendesk integration using SAML 2.0.

Spring Boot authentication worked successfully. Zendesk encountered an HTTP 429 error during redirection.

## Business Problem

Employees need secure access to company applications without managing separate passwords for every system.

## Project Objectives

- Configure Okta as the Identity Provider.
- Implement SSO using OpenID Connect (OIDC).
- Configure Zendesk using SAML 2.0.
- Manage application access through groups.
- Troubleshoot authentication and redirect issues.

## Tools and Technologies

- Okta Identity Engine
- Spring Boot
- OpenID Connect (OIDC)
- SAML 2.0
- Zendesk
- Okta System Log

## Step 1 – Configure Okta

1. Sign in to the Okta Admin Console.
2. Open Applications → Applications.
3. Select Create App Integration.
4. Configure the application authentication method.
5. Assign the appropriate test users or groups.

## Step 2 – Spring Boot SSO Integration

1. Create an OIDC Web Application in Okta.
2. Configure the required sign-in redirect URI.
3. Save the application integration.
4. Retrieve the Client ID and Client Secret.
5. Configure the Spring Boot application with the Okta issuer and credentials.
6. Start the Spring Boot application.
7. Sign in through Okta.
8. Verify that authentication returns the user to Spring Boot.

### Result

✅ **Successful**

The Spring Boot sample successfully authenticated through Okta.

## Step 3 – Zendesk SAML Integration

1. Add the Zendesk application in Okta.
2. Configure SAML 2.0 settings.
3. Review the Zendesk service provider settings.
4. Assign the application to Group-IT.
5. Review the test user's profile and application assignment.
6. Launch Zendesk from the Okta dashboard.
7. Observe the authentication redirect.

### Result

⚠️ **Unresolved**

Zendesk returned an HTTP 429 error after the redirect setting was enabled. Successful SAML authentication was not verified.

## Step 4 – Troubleshooting

### Issue

Zendesk initially stayed on the Okta dashboard or continued loading. After enabling the redirect setting, an HTTP 429 error appeared.

### Checks Performed

- Reviewed the application assignment.
- Confirmed the user belonged to the IT group.
- Reviewed user attributes.
- Created a Zendesk test account and confirmed direct login worked.
- Retested the SSO redirect.

### Next Steps

- Review Okta System Log events.
- Verify Zendesk SAML settings and certificate configuration.
- Identify which service returned the HTTP 429 response.
- Retest the integration after resolving the issue.

## Project Results

| Component | Status |
|---|---|
| Okta application configuration | ✅ Completed |
| Spring Boot OIDC SSO | ✅ Successful |
| Zendesk application assignment | ✅ Completed |
| Group-IT access assignment | ✅ Completed |
| Zendesk SAML SSO | ⚠️ Unresolved |

## Skills Demonstrated

- Identity and Access Management (IAM)
- Single Sign-On (SSO)
- OpenID Connect (OIDC)
- SAML 2.0
- Identity Provider and Service Provider configuration
- Group-based access control
- Authentication troubleshooting

## Screenshots

Add sanitized screenshots of the following

- Okta application integrations
- Spring Boot successful login
- Zendesk SAML configuration
- Group-IT application assignment
- HTTP 429 error

## Key Takeaways

I successfully demonstrated SSO using Spring Boot and Okta. The Zendesk integration provided practical experience with SAML configuration, application assignments, and troubleshooting.

## References

- [Okta Spring Boot SSO Guide](https://developer.okta.com/docs/guides/sign-into-web-app-redirect/spring-boot/main/)
- [Zendesk SAML Integration Guide](https://support.zendesk.com/hc/en-us/articles/4408821683738-Setting-up-SAML-single-sign-on-with-Okta)
