Every module in RescueMe which have localized strings, should define a localization domain. Each domain should define all localized strings, which are reusable across the module, as constants. This procedure describes the process of creating one.

###Create a domain file

A domain file has the format `<module>.domain.php`, where `<module>` is the name of the module. 

This file, must, by convention, be located in the folder `module/locale/domain`.

###Localize strings in the domain

See [Localizing strings in a domain](Localizing string in a domain).