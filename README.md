# Salesforce Plugin

This Dataiku DSS plugin lets you read and write data from / to from your [Salesforce](https://www.salesforce.com) account.

Documentation: https://www.dataiku.com/product/plugins/salesforce/

### Changelog

**Version 2.5.2 (2026-12-22)**

- Add option to deactivate pandas' columns types inference on write recipe

**Version 2.5.1 (2026-12-03)**

- Added Refresh Token Rotation to SSO presets
    - If an issue with token rotation is not fixed with this upgrade, it might be necessary to recreate the preset(s) involved.
- Renamed libs to avoid collisions

**Version 2.5.0 (2026-11-09)**

- Added Cobuild support to the Salesforce datasets and write recipe

**Version 2.4.0 (2026-10-02)**

- Add scopes, token and authorization endpoints overrides to the SSO preset

**Version 2.3.0 (2026-09-21)**

- Add a new "Client Credentials Flow" preset
- Add a new "JWT bearer Flow" preset
- Add a new sandbox SSO preset
- Deprecate "Username-Password" preset
- Deprecate "JSON token" authentication method

**Version 2.2.0 (2026-01-09)**

- Adding Read timeout parameter with default value set to 120 instead of 30
- Adding Write timeout parameter with default value set to 10 like before
- Updates meta category and tags

**Version 2.1.1 (2025-11-13)**

- Adding load sample query function

**Version 2.1.0 (2025-05-07)**

- Adding agent tools for contact creation and account lookup

**Version 2.0.0 (2024-10-21)**

* New: Using SalesForce v61.0 API

**Version 1.2.1 (2020-12-03)**

* Fixed: Allow empty security token

**Version 1.2.0 (2020-07-21)**

* New: Recipe for writing or updating a Salesforce object
* New: Support two new authentication methods: Username-Password via plugin presets and SSO (OAuth2) with per-user credentials mode
* Fixed: Python 3 comptability

If you upgrade from 1.1.0, the plugin will continue to work. However, at the first edit of the settings of a dataset, you will need to set "Authentication method =  JSON token (⚠️ This authentication method is to be deprecated by Salesforce)".

**Version 1.1.0 (2017-12-01)**

* Fixed: the number of rows returned by the plugin is now enforced (that fixes an issue with DSS 4.1.0)
* New: Report dataset (beta)

**Version 1.0.0 (2017-06-12)**

* Enhanced: the SOQL query field is now multi-line
* More consistency in the naming of the python-connectors

**Version 0.1.1 "beta 2" (2017-04-18)**

* Fixed: Schema of the output of datasets
* Enhanced: DSS shows an error when not able to refresh the JSON token (recipe)

**Version 0.1.0 "beta 1" (2017-04-03)**

* New: Recipe to refresh the token
* New: The token can be stored in a file. This way, it can be shared by all datasets.
* New: Dataset to get records of an Object
* Enhanced: Clean null values when output format is 'Readable with columns'

**Version 0.0.2 "alpha 2" (2017-02-28)**

* New dataset available: `List View records` and `SOQL query`
* Improved documentation

**Version 0.0.1 "alpha 1" (2017-02-17)**

* Initial release
* Two datasets available: `List objects` and `SOQL query`


## Roadmap

* Debugging! Please submit feedbacks.
* Report: support of other formats (summary and matrix reports) and asynchronous calls

### Licence

Copyright 2020-2021 Dataiku SAS

This plugin is distributed under the Apache License version 2.0
