# Introduction

This page outlines what is needed and the steps required for migrating from another Domain Mapping plugin to Dark Matter. **This is essential reading for anyone wishing to use Dark Matter on a pre-existing website using one of the following plugins.**

# General check list

The following is a general check list to make sure you have all the relevant things checked and are ready to perform a migration. Also please ensure you read the plugin specific migration guides for any additional information.

* You are essentially hosting multiple WordPress sites together in a single multisite? Or, if you are selling capacity on your WordPress multisite, the software-side of the implementation (if you have one) is bespoke or custom built?
* You want a separate domain for the Admin area and mapped domains for your main website?
* Your root website (blog "1") is not used or is the admin domain?
* Third party cookies are an acceptable single-sign-on solution?
* Identified a period of downtime by researching your traffic Analytics tool (Google Analytics, Jetpack Stats, Woopra, etc)?
* You have read the caveats around HTTPS?
* You have read and understood the caveats with Jetpack?

If the answer is "Yes" to the above, then Dark Matter could be the plugin for you! If some are no / maybe then we recommend setting up a test environment in isolation and evaluating Dark Matter for your needs.

As Dark Matter is a highly opinionated plugin by design, then you may find its operation to be wholly unsuitable for your needs. So make absolutely sure it is best for you.

## WPMUDev Domain Mapping (https://premium.wpmudev.org/project/domain-mapping/)

WPMUDev Domain Mapping is provided alone or as a bundle of plugins / themes offered by developers at WPMUDev. It is a very powerful plugin and is highly recommended if the features it, and feature-added plugins, provide matches your needs.

### Do you use any of the following plugins as well as Domain Mapping from WPMUDev?

* Multi-Domains - https://premium.wpmudev.org/project/multi-domains/
* Pro Sites - https://premium.wpmudev.org/project/pro-sites/

If the answer is yes, then our recommendation is to stick with WPMUDev Domain Mapping. *These plugins are designed to work together and WPMUDev provide guarantees and support for the functionality providing by these plugins. Whereas Dark Matter, does not.*

### What happens when I disable WPMUDev Domain Mapping and activate Dark Matter?

The good news is that both plugins are work closely that the mapped domains and the choice of primary domains is reinstated in Dark Matter without any additional steps.

However this only applies to the Admin GUI and not necessarily to the functional operation itself. Once Dark Matter is activated, you will need to replace sunrise.php with the one provided in Dark Matter. This can be achieve using the following command in Unix-based operating systems (we assume the terminal is already `cd` into the WordPress installation directory);

```
cp wp-content/plugins/dark-matter/sunrise.php wp-content/sunrise.php
```

You should not need to invalidate session Cookies as WPMUDev Domain Mapping and Dark Matter use the same technique and create the same authentication cookies. In our tests, pre-existing logged in sessions continue to work without issue.
