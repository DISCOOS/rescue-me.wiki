Every module in RescueMe which have localized strings, should define a localization domain. Each domain should define all reusable localized strings as constants. This procedure describes the process of creating one.

###1) Create a domain file

A domain file has the format `<module>.domain.php`, where `<module>` is the module name. 

This file, must, by convention, be located in the folder `module/locale/domain`.

###2) Register the domain in RescueMe locale

Define a constant with format `DOMAIN_<MODULE>` in `inc/locale.inc.php`, where `<MODULE>` is the module name in capital letters. 

###3) Localize strings in the domain

See [Localizing strings in a domain](Localizing string in a domain).

###4) Create PO-file 

Every domain is associated with a PO-file. [Use PoEdit](Translate localized strings with PoEdit) or a similar tool to generate the PO-file automatically from source code in this domain.

###5) Translate localized strings supported locales

See [Translate localized strings with PoEdit](Translate localized strings with PoEdit).