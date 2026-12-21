### Fixed

- The field definitions load from the finalised IHFC Controlled Vocabularies again. Version 0.1.0
  linked the correction flags to three collections the vocabularies no longer publish, so loading
  the field definitions failed. Each correction flag (`C11`–`C19`) now links to its own
  collection, such as `https://w3id.org/ihfc-iugg/vocabularies/heat-flow-corrections/in-situ`,
  and `C31` and `C32` link to the collections `temperature-method/top` and
  `temperature-method/bottom`.
