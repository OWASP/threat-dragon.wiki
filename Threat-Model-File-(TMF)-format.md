## Threat Model File format

The Threat Model File (TMF) format is intended to define how to store threat models so that they can be used by many threat modeling tools.

The file format used in Threat Dragon versions 1.x and 2.x are incompatible with other open source Threat Modeling files such as pytm, Threagile and Open Threat Model.
It would be good to define a schema that is flexible enough to easily convert from the existing:

- [OWASP Threat Dragon][td] versions 1.x and 2.x
- [OWASP pytm][pytm] pythonic threat modeling
- [Threagile][threagile] Agile threat modeling toolkit
- [Open Threat Model][otm] (OTM)

[otm]: https://github.com/iriusrisk/OpenThreatModel
[pytm]: https://owasp.org/www-project-pytm/
[td]: https://github.com/OWASP/threat-dragon/
[threagile]: https://threagile.io

## Constituent parts

### 