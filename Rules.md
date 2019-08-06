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
| MA-007 | Checks whether a Parameter references a CompoundParameterType where the isFinalized property is false | Warning | - |
| MA-008 | Checks whether the source and target property of a BinaryRelationship are contained by the same Iteration that contains the BinaryRelationship | Warning | - |
| MA-009 | Checks wheter a referenced Category is the in chain of Reference Data Libraries | Error | - |
| MA-010 | Checks whether a CategorizableThing is a member of an abstract Category | Error | - |
| MA-011 | Checks whether a referenced ReferenceSource is the in chain of Reference Data Libraries | Error | instances of DomainOfExpertise, DomainOfExpertiseGroup, EngineeringModelSetup, ParticipantRole, PersonRole, ReferenceDataLibrary are excluded from this check |
| MA-012 | Checks whether a referenced ParameterType is the in chain of Reference Data Libraries | Error | - |
| MA-013 | Checks whether a referenced MeasurementScale is the in chain of Reference Data Libraries | Error | - |
| MA-014 | Checks whether a referenced MeasurementUnit  is the in chain of Reference Data Libraries | Error | - |
| MA-015 | Checks wheteher a DefinedThing as at most one Definition  per natural language | Error | - |
| MA-016 | Checks whether an ElementDefinition conaints parameters that have unique names | Error | - |
| MA-017 | Checks whether an ElementDefinition conaints parameters that have unique shortnames | Error | - |
| MA-018 | Checks whether EmailAddress.value is a valid email address as specified in IETF RFC 5321 | Error | - |
| MA-019 | Checks whether a referenced FileType is the in chain of Reference Data Libraries | Error | - |