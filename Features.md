# Key Features
* Export Configuration
    * device (default domain)
    * service (application domain)
        * define additional objects to be exported (e.g. Log Target)
* Split Configuration
    * split export.xml in to smaller pieces based on simple rules
* Tokenization
    * partially automatic for device export
    * very basic for services
* Configuration Comparison
    * pack2compare (environment specific)
* Service Templates
    * seed
    * clone
* Deployment
    * generate environment specific deployment artifacts (ZIP) based on tokens (property files)
    * quiesce/unquiesce service on deployment
* Customizable / Expandable

# Additional Features
* Possibility to store and optionally encrypt passwords
* Support for deployment policies
* Silent execution from command line
    * Ant/Java based
* Generate and distribute service specific certificates
* Special HSM support
    * exchange KWK between two devices
* Sanitize error report
    * based on the user's property (password) file
* Supports SSH tunneling (single hop)
* Detect and delete orphaned objects (experimental)
* Deployment package verification
    * check for tokens not being replaced
    * basic schema validation

# Caveats
* Knowledge requirements
    * expects some basic developer skills
    * learning curve
    * Ant
* No IBM support
    * the approach to extract, split and “manually” generate service artifacts is not supported and discouraged
* No full service/object coverage
    * approx. 60% of the DataPower objects get handled automatically
    * only tested/used on XS40/XG45/XI50/XI52/IDG
* Manual update
    * new features and changes need to be implemented manually
* Not 100% foolproof 
* Not 100% bugfree