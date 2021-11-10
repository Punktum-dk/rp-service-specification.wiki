These are the release notes for the DK Hostmaster Registrar Portal Service (RP), they are added here to support the service specification to which they are related.

Historic releases will not be added at this time.

# Release 3.0.6 of the Registrar Portal Service (RP)

This is a minor bug fix release, it addresses:

- Accept of role would sometimes result in an database error, the operation would succeed, but the communication to the use would fail

- The status of cancelled for a domain name was missing as a search criteria, it has now been added

# Release 3.0.5 of the Registrar Portal Service (RP)

This is a minor bug fix release, it addresses:

- An issue where accept of name server roles would time out and fail. This is listed on the "[Known Issues](https://www.dk-hostmaster.dk/en/known-issues)" as \#9776

- Issues in regard to risk assessment, where requests for ID-control would be generated, when not deemed necessary

- Issue with filtering on periods in the WHOIS search used in the Registrar Portal has been fixed

- Manual renewals for registrar managed domain names no longer send an email to the registrant

- UI text change, where the use of the word transfer could be confusing, due to it's previous use for owner change

- UI text change to receipt for process for becoming billing contact

- UI improvement to status indication in domain listing

# Release 3.0.4 of the Registrar Portal Service (RP)

This in a minor bug fix release

- In the Registrar portal archived account transactions showed nothing if start or end dates for the query are changed, this has now been addressed

# Release 3.0.3 of the Registrar Portal Service (RP)

This is an major bug fix release

- It addresses the issue with lacking ability to enable 2FA (2-factor authentication) for both single users and on policy level for the registrar account

# Release 3.0.2 of the Registrar Portal Service (RP)

This is a minor maintenance release

- Removing obsolete email address and fax number from website footer and other relevant places

# Release 3.0.1 of the Registrar Portal Service (RP)

This is a minor bug fix release, with primarily language and text corrections

- The text explanation in regard to glue records was not correct and too strict
- The listing products would contain Danish, this has been corrected to English, since RP only supports English
- The error message for the PowerBI integration was emitted in Danish, this has been corrected to English, since RP only supports English

# Release 3.0.0 of the Registrar Portal Service (RP)

This major release primarily introduces support for registrar/registrant management model. The article "[New basis for collaboration between registrars and DK Hostmaster](https://www.dk-hostmaster.dk/en/new-basis-collaboration-between-registrars-and-dk-hostmaster)" outlines the overall concept.

Secondarily the release introduces a new process for changing name servers for a domain name registered with the DK Hostmaster registry.

More specific details are listed below.

- The domain name registration/application form has been extended with the ability to specify management model, it can be overridden per application, else it will use the default set for the registrar account (see below). See the [RP Service Specification](https://github.com/DK-Hostmaster/rp-service-specification/tree/3.0#domain-name-application)

- The domain name registration/application form has been extended with the ability to specify renewal policy, it can be overridden per application, else it will use the default set for the registrar account (see below). See the [RP Service Specification](https://github.com/DK-Hostmaster/rp-service-specification/tree/3.0#domain-name-application)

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
