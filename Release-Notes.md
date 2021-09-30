These are the release notes for the DK Hostmaster Registrar Portal Service (RP), they are added here to support the service specification to which they are related.

Historic releases will not be added at this time.

# Release 3.0.2 of the Registrar Portal Service (RP)

- This is a minor maintenance release, removing obsolete email address and fax number from website footer and other places

# Release 3.0.1 of the Registrar Portal Service (RP)

- A wrong text explanation in regard to glue records
- The contents of Danish text when listing products. RP is always in English
- The error message for the PowerBI integration, which is in Danish. RP is always in English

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
