## Model Analysis Rules

The following table provides an overview of the Rules:

| ID     | Description | Default Severity | Notes |
| ------ | ----------- | ---------------- | ----- |
| MA-001 | Checks whether the specified LanguageCode exists in the SiteDirectory | Warning | - |
| MA-002 | Checks whether the specified LanguageCode is a valid LanguageCode as specified in ISO 639-1 part 1 or part 2 | Warning | - |
| MA-003 | Checks whether a CategorizableThing is a member of the same Category more than once, including via category sub-classing | Warning | - |
| MA-004 | Checks whether a Thing references a Deprecated Thing where isDeprecated = true | Warning | - |
| MA-005 | Checks whether the Owner DomainOfExpertise is one of the activeDomains of the EngineeringModelSetup that is referenced by the container EngineeringModel | Warning | - |
| MA-006 | Checks whether the ShortName of a ShortNamedThing is valid | Error | - |