# Punktum dk Registrar Portal Wiki

## Release Notes
These are the release notes for the Punktum dk Registrar Portal. The service specification can be found here: https://github.com/Punktum-dk/rp-service-specification

## Registrar Portal Version 4.10.0
### Release Date: 13-10-2026
### Features
* Fast track transfer program: test transfers include the user's ID validation status, which can be chosen on the test page
* New address search for Danish addresses when creating and editing contacts

## Registrar Portal Version 4.9.0
### Release Date: 30-09-2026
Minor bug fixes and improvements.

## Registrar Portal Version 4.8.0
### Release Date: 01-07-2026
### Features
* Fast track transfer program: registrars can register an endpoint URL and API key, activate the program and test transfers with their own registrar handled domain names
* Registrar public information extended with starting prices for registration, renewal and transfer in a chosen currency, and whether the registrar uses resellers
* Registration price is required when taking part in Punktum dk's referral program
* The "Registrar management" service is no longer shown in the registrar public information
* New domain status label: "Suspended - temporary restoration not approved"
### Bug fixes
* Various minor bug fixes and improvements

## Registrar Portal Version 4.7.0
### Release Date: 05-05-2026
### Features
* New help texts explaining the use of the primary and secondary email, and which email is published in WHOIS
* DS record digest help text updated to cover digest types 2 (SHA-256) and 4 (SHA-384) only
### Bug fixes
* Layout and wording on the domain renewal receipt
* Error when creating a contact that matches an existing user

## Registrar Portal Version 4.6.0
### Release Date: 19-03-2026
### Features
* Pre-release of feature changes related to new administration model:
  - New domain names are registered and renewed for one year only
  - All domain names are registrar handled, the registrant handled option is removed
  - Change of registration period is no longer available
### Bug fixes
* Company address not shown after CVR lookup on the contact form

## Registrar Portal Version 4.5.0
### Release Date: 11-02-2026
### Features
* Contacts with a pending email change now show the new email, its expiry date and who is responsible for verifying it (registrar or registry)
* Email verification status shown on contact details
### Bug fixes
* Wrong requester name in DS record notifications
* Various minor bug fixes and improvements

## Registrar Portal Version 4.4.0
### Release Date: 14-01-2026
### Features
* Selection of preferred verification model (registrar/registry) on the registrar account
* Addition of verification elements in the web based contact and domain creation and display flows
### Bug fixes
* Various minor bug fixes and improvements

## Registrar Portal Version 4.3.0
### Release Date: 20-11-2025
### Features
Simplification of portal user privilege groups. The current 6 different roles; administrator, registrar, registrant, proxy, billing contact and name server management, will be converted into three groups:

* Administration - this privilege group gives full access to the portal. Managing registrar account details, portfolio and accounting.
* Portfolio management - this privilege group gives access to manage the portfolio and accounting functions. Registrar account management excluded.
* Accounting - this privilege group gives access to manage accounting functions. Registrar account and portfolio management excluded.

With the transition to privilege groups, linked users will no longer have access to manage the objects to which they are linked.
To continue managing the objects in RP/EPP that are currently associated with a linked user, the roles on the object must be taken over by the REG handle.

## Registrar Portal Version 4.2.0
### Release Date: 30-10-2025
### Features
* Allow usage of REG-handles as proxy and name server administrator
* Ability to specify sole proprietorship status on registrar handled contacts
* Select preferred communication channel (email and/or epp poll) for specific message types
* Syntax validation of phone numbers added to contact create and contact update flows
### Bug fixes
* Various minor bug fixes and improvements

## Registrar Portal Version 4.1.0
### Release Date: 17-09-2025
### Features
* The date of the registrants acceptance of Punktum dk's terms for the right to use a .dk domain is now mandatory when completing the change of registrant proces.
### Bug fixes
* Various minor bug fixes and improvements

## Registrar Portal Version 4.0.0
### Release Date: 27-05-2025
### Features
As part of this upgrade, the Registrar Portal service will be migrated to a modernized infrastructure. This new setup is a significant step forward, as it will allow us to:
* Enhance Performance and Maintainability: Streamline operations and facilitate future updates.
* Accelerate Improvements: Manage poll message content through configuration, allowing a faster turnaround on bug fixes and feature enhancements, including upcoming NIS2-related functionality.
* Increase Flexibility: Deliver faster improvements and bug fixes to existing features.
### Bug fixes
* Various minor bug fixes and improvements

## Registrar Portal Version 3.18.0
### Features
* The date of the registrants acceptance of Punktum dk's terms for the right to use a .dk domain has now been made required when submitting domain applications.
* The billing contact role is now transferred to the REG-handle when linking a WHOIS handle that has the billing contact role for one or more domain names
* Improved editing of contact addresses
* Improved creation and validation of new contacts
### Bug fixes
* Missing DNSSEC algorithms 15 and 16 labels
* Various minor bug fixes and improvements

## Registrar Portal Version 3.17.0 
### Features
* Enable graceful locking of user on failed login. Instead of locking the user 24 hours before new login can be completed, the locking period now starts with n minutes and is gradually increased based on number of failed attempts
* Referral setup within public information now offers specification of currency code related to domains registrant price. Furthermore it is now possible to indicate if registrar offers website builder functionality
* Improvements related to WHOIS search functionality
### Bug fixes
* Various minor error and layout corrections

## Registrar Portal Version 3.16.0 
### Features
* Feature request #2263: Enable registrars to define which EPP service user should be default recipient of all poll messages
### Bug fixes
* Various minor error and layout corrections

## Registrar Portal Version 3.15.1
### Bug fixes
* Various minor error and layout corrections

## Registrar Portal Version 3.15.0
### Features
* Change company name from DK Hostmaster A/S to Punktum dk A/S
* Introducing additional properties on registrar public information setup
### Bug fixes
* Timeout when removing DNSSEC keys
* Various minor error and layout corrections

## Registrar Portal Version 3.14.1 
### Bug fixes
* Known Issue #2420: Error updating contact secondary email 
* Improved handling of contact information sync with Danish business registry (CVR)
* Various minor error and layout corrections

## Registrar Portal Version 3.14.0 
### Features
* Added new report "Incentive Potential"
### Bug fixes
* Minor error and layout corrections

## Registrar Portal Version 3.13.0 
### Features
* Remove option to select paper invoice
### Bug fixes
* Known issue #2193: Missing receipt when completing payments to prepaid account
* Minor error and layout corrections

## Registrar Portal Version 3.12.0 
### Features
- Reporting on incentive agreement data
### Bug fixes
- Error handling when attempting to change domain owner to registrant with expired ID control
- Remove incorrect display of pending waiting list requests
- Portal users with payer role unable to update prepaid account notification thresholds
- Error when attempting to perform payments to prepaid account
- Minor error and layout corrections

## Registrar Portal Version 3.11.0 
### Features
- Known issue 2142: Allow transfer to registrar handling without triggering ID control
### Bug fixes
- Known issue 2147: Error when attempting renew via registrar portal
- Various minor layout and bug fixes

## Registrar Portal Version 3.10.0 
- Known issue 1956: Enable registrar alerts on prepaid balance
- Internal workflow improvements
- Various minor layout and error corrections

## Registrar Portal Version 3.9.0 
- Improvements related to domain restore
- Invoice specifications not accessible in registrar portal [known issue #1981]
- Using external source for validation of EAN number (electonic invoice address for public Danish, Greenland og Faeroese institutions)
- Download all financial documents for selected period in one click
- Internal redelegation failing
- Various minor layout and error corrections

## Registrar Portal Version 3.8.0 

- Customer support form embedded in portal
- Asynchronous processing of creating, updating and deleting portal and service users
- Not possible to update contact information or contact details
- Various minor layout and error corrections

## Registrar Portal Version 3.7.0 

- Enable usage of alternate registrar email for receiving financial documents [known issue #10511]

## Registrar Portal Version 3.6.0 

- Allow only cancellation on todays date for non-activated domains
- Bug fix related to account and portfolio reporting
- Various minor layout and error corrections

## Registrar Portal Version 3.5.0 

- Improvements to existing user match on user creation (RP)
- Enable auto/force option on user creation (RP)
- Registration of nameservers on non .dk domains not allowed (RP - known issue #11317)
- Error on Authinfo tokens issued for domains with VID service (RP - known issue #11489)
- Various minor layout and error corrections (RP)

## Registrar Portal Version 3.4.0 

- Required changes to support upgraded database infrastructure
- Improved payment setting handling
- Various minor layout and error corrections

## Registrar Portal Version 3.3.0 

- Some registrars are lacking the ability to add name servers and name server administrators to their registrar account in the registrar portal. This is when no WHOIS handle pointing to name server administrator is linked to their account. [known issue #9941]
- Correction of file handling when downloading invoices
- Correction to search timeouts
- Receipt to former nameserver administrator on completed redelegation
- Various minor layout and error corrections

## Registrar Portal Version 3.2.0 

- Allow manual renewal up to the expiration date for a domain [known issue #10288]
- Correction of error in RP when attempting to redelegate domain to 3 or more nameservers, where 1 nameserver is inactive
- Correction of output error in RP when approving change of nameservers initiated using NSU service
- Correction of file naming when downloading invoices as PDF via RP
- Various minor layout and error corrections


## Registrar Portal Version 3.1.0 

A feature and bug fix release

- We have addressed the issue of the expiry dates being dependent on the status of the underlying financial transactions. The expiry dates are now updated only when the period is changed by renewals or cancellations. This addresses the issue on the "[Known Issues](https://www.dk-hostmaster.dk/en/known-issues)" listed identified as \#9902

- We observed that the export facility in our PowerBI integration, displaying reports to the registrars, did not work. This has now been fixed and it should be possible to export directly from the intergration

- We have adjusted the business rules in relation to editing registrants under registrar management, so this is now possible via EPP and the registrar portal (RP) as the proxy role. This addresses the issue on the "[Known Issues](https://www.dk-hostmaster.dk/en/known-issues)" list, identified as \#9944

- For the same feature (above) we have disabled the notification from Punktum dk A/S to the registrant, any necessary communication is expected handled by the registrar

- We have improved the authorization token format. The format and feature has been added to the [RP service specifcation version 3.1](https://github.com/Punktum-dk/rp-service-specification/tree/3.1). Do note the implementation is backwards compatible so already issued and active authorizations are still supported

- We have disabled the ability to do a change of registrant to the existing registrant, so an error message is displayed instead

- Unlinking of WHOIS handles from a registrar account is now handled as a background process, so the operation does not time out

- We have improved the implementation of the integration with background workers, so this is more stable

- Correction to TLD handling where some TLDs where not recognized

- In addition some GUI and text adjustments to explicitly clarify the use of the term 'transfer'

## Registrar Portal Version 3.0.6 

This is a minor bug fix release, it addresses:

- Accept of role would sometimes result in an database error, the operation would succeed, but the communication to the use would fail

- The status of cancelled for a domain name was missing as a search criteria, it has now been added

## Registrar Portal Version 3.0.5 

This is a minor bug fix release, it addresses:

- An issue where accept of name server roles would time out and fail. This is listed on the "[Known Issues](https://www.dk-hostmaster.dk/en/known-issues)" as \#9776

- Issues in regard to risk assessment, where requests for ID-control would be generated, when not deemed necessary

- Issue with filtering on periods in the WHOIS search used in the Registrar Portal has been fixed

- Manual renewals for registrar managed domain names no longer send an email to the registrant

- UI text change, where the use of the word transfer could be confusing, due to it's previous use for owner change

- UI text change to receipt for process for becoming billing contact

- UI improvement to status indication in domain listing

## Registrar Portal Version 3.0.4 

This in a minor bug fix release

- In the Registrar portal archived account transactions showed nothing if start or end dates for the query are changed, this has now been addressed

## Registrar Portal Version 3.0.3 

This is an major bug fix release

- It addresses the issue with lacking ability to enable 2FA (2-factor authentication) for both single users and on policy level for the registrar account

## Registrar Portal Version 3.0.2 

This is a minor maintenance release

- Removing obsolete email address and fax number from website footer and other relevant places

## Registrar Portal Version 3.0.1 

This is a minor bug fix release, with primarily language and text corrections

- The text explanation in regard to glue records was not correct and too strict
- The listing products would contain Danish, this has been corrected to English, since RP only supports English
- The error message for the PowerBI integration was emitted in Danish, this has been corrected to English, since RP only supports English

## Registrar Portal Version 3.0.0 

This major release primarily introduces support for registrar/registrant management model.

Secondarily the release introduces a new process for changing name servers for a domain name registered with the Punktum dk registry.

More specific details are listed below.

- The domain name registration/application form has been extended with the ability to specify management model, it can be overridden per application, else it will use the default set for the registrar account (see below). See the [RP Service Specification](https://github.com/Punktum-dk/rp-service-specification/tree/3.0#domain-name-application)

- The domain name registration/application form has been extended with the ability to specify renewal policy, it can be overridden per application, else it will use the default set for the registrar account (see below). See the [RP Service Specification](https://github.com/Punktum-dk/rp-service-specification/tree/3.0#domain-name-application)

- The registrar can specify the default management model for domain name applications, it can be overridden as mentioned above, else it will use the default specified on the registrar account. The standard default is registrant management, since this is the management model used prior to the introduction. It can be changed at the registrars convenience

- The registrar can specify the default renewal model for domain names, it can be overridden as mentioned above, else it will use the default specified on the registrar account. The standard default is auto-renewal, since this is the policy in place prior to the introduction. It can be changed at the registrars convenience

- Support for removal of DSRECORD ownership, providing a more flexible and transparent model for enabling and disabling DNSSEC and handling DSRECORDs

- Removal of the DNSSEC switch to enable and disable DNSSEC. This is now handled implicitly by the precence of DSRECORDs, see above

- The process for changing period for a domain name as billing contact, no longer requires the acknowledgement of the proxy or registrant

- The ID-control requirement has been cemented in more business procesess, so for a domain name where the registrant has not met ID-control requirements, it is not possible to:

  - Change registrar
  - Change billing
  - Change admin/proxy
  - Restore domain
  - Change registrant (owner change)
