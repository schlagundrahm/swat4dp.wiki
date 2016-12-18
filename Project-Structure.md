# < tenant >-swat-dp-infra
* defines the general setup
* contains user settings
* device-sets (→ devices project)
* zones
* environments
* domains
* services

### Folder Structure
* __config__ (folder for environment specifica)
  * __device-sets__
    * _device-sets.properties_ (defines all available device sets)
    * _dev-devices.properties_ (devices in the development environment)
    * _test-devices.properties_ (devices in the test environment)
    * _prod-devices.properties_ (devices in the production environment)
  * __zones__
    * __dmz__
      * __envs__
        * __dev__
          * __domains__
            * _public.properties_
          * _dev.properties_
        * __test__
          * __domains__
            * _public.properties_
          * _test.properties_
        * __prod__
          * __domains__
            * _public.properties_
          * _prod.properties_
        * _envs.properties_
    * _crypto.properties_
* __settings__
  * _myusername.properties_
* _build.properties_
* _build.xml_


# < tenant >-swat-dp-devices
* contains device configuration (default domain)

### Folder Structure
* __config__ (folder for device specifica)
  * _dp-dev-01.properties_ (device specific properties)
  * _dp-test-01.properties_
  * _dp-test-02.properties_
  * _dp-prod-01.properties_
  * _dp-prod-02.properties_
* __master__ (e.g. custom stylesheets, RBM files)
  * __common__ (valid for all devices)
    * __local__
      * _custom-ui.xml_
      * _ldap-auth.xsl_
      * _index.html_
    * __pubcert__
      * ...
    * __sharedcert__
      * ...
  * __dp-dev-01__ (valid for the development device #1 only)
    * __cert__
      * _dp-dev-01.acme.com.pem_
  * __dp-test-01__ (valid for the test device #1 only)
    * __cert__
      * _dp-test-01.acme.com.pem_
  * __dp-test-02__ (valid for the test device #2 only)
    * __cert__
      * _dp-test-02.acme.com.pem_
  * __dp-prod-01__ (valid for the production device #1 only)
    * __cert__
      * _dp-prod-01.acme.com.pem_
  * __dp-prod-02__ (valid for the production device #2 only)
    * __cert__
      * _dp-prod-02.acme.com.pem_
* __xcfg__ (splitted XML configuration of the default domain)
  * __common__ (valid for all devices)
    * _default-01-network.xcfg_
    * _default-02-radiuas.xcfg_
    * _default-03-dns.xcfg_
    * ...
    * _default-70-misc.xcfg_
    * _default-80-domains.xcfg_
  * __dp-dev-01__ (valid for the development device #1 only)
    * _default-80-domains.xcfg_  
* _build.properties_
* _build.xml_


# < tenant >-swat-dp-services-< zone >-< domain >-< service >
* defines a single service
  * for a specific zone and
  *" for a specific domain
* project naming pattern:
  * tenant prefix (e.g. your comany name or abbreviation)
  * -swat-dp-services- (
  * zone qualifier (e.g. intra, out or dmz; as specified in the infra project)
  * domain qualifier (short name of the application domain as specified in the infra project)
  * service name (e.g. disptacher; not necessarily the same name as the service object name)

### Folder Structure
* __config__ (folder for environment specifica)
  * __export__
    * _service-export-object-list.xml_ (additional objects to be exported e.g. log target)
  * _dev.properties_ (envrionment specific properties)
  * _test.properties_
  * _prod.properties_
* __master__ (e.g. custom stylesheets, WSDL/XSD files, AAA files)
  * __common__ (valid for all environments)
    * __local__
      * __dispatcher__
        * _foobar.xsl_
  * __dev__ (valid for the development environment only)
    * __cert__
      * _dispatcher-dev.acme.com.pem_
  * __test__ (valid for the test environment only)
    * __cert__
      * _dispatcher-test.acme.com.pem_
  * __prod__ (valid for the production environment only)
    * __cert__
      * _dispatcher.acme.com.pem_
* __xcfg__ (splitted XML configuration)
  * __common__ (valid for all environments)
    * _dispatcher-10-crypto.xcfg_
    * _dispatcher-15-fsh.xcfg_
    * ...
    * _dispatcher-80-service.xcfg_
    * _dispatcher-90-logtarget.xcfg_
  * __dev__ (valid for the development environment only)
    * _dispatcher-15-fsh.xcfg_  