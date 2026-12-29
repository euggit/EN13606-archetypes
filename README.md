# EN 13606 Archetype of Occupational Health Assessment Summary

An EN ISO 13606 archetype of the occupational health assessment summary, three sample instances of it, the XML schemas
the instances are checked against, and a script that runs the check. The repository is cited as a source in:

- E. Krastev, D. Tcharaktchiev, P. Kovachev, S. Abanos. *Occupational health assessment summary designed for semantic
  interoperability*. International Journal of Medical Informatics, 178 (2023), 105207. DOI:
  [10.1016/j.ijmedinf.2023.105207](https://doi.org/10.1016/j.ijmedinf.2023.105207).
- E. Krastev, P. Kovachev, S. Abanos, D. Tcharaktchiev. *Exchange of Occupational Health Assessment Summaries Based on
  the EN 13606 Standard*. Annual of Sofia University "St. Kliment Ohridski", Faculty of Mathematics and Informatics, 111
  (2024), 139-152. DOI: [10.60063/GSU.FMI.111.139-152](https://doi.org/10.60063/GSU.FMI.111.139-152).

## Contents

- `1-reference-model` - the XML schema of the EN ISO 13606 Reference Model, `EN13606-RM.xsd`, and the schema of its data
  types, `TS14796-dataTypes.xsd`, which the first one includes.
- `2-archetypes` - the archetype, `CEN-EN13606-COMPOSITION.OccupationalHealthAssessmentSummary.v3EN.adl`. Its identifier
  is `CEN-EN13606-COMPOSITION.OccupationalHealthAssessmentSummary.v1`.
- `3-instances` - the three sample instances: `CEN-EN13606-COMPOSITION.OccupationalHealthAssessmentSummary.v3EN.xml`
  (No. 1), `CEN-EN13606-COMPOSITION.OccupationalHealthAssessmentSummary.v3EN_SAdata.xml` (No. 2) and
  `instanceCOMPOSITION.OccupationaHealthAssessmentlSummary - instance.xml` (No. 3).
- `4-validity-check` - the script `validate.ps1` and three launchers for it.

## Validity of an instance

An instance is valid when it passes two steps:

1. **Structural validity** - the instance matches the XML schema of the Reference Model.
2. **Semantic validity** - the instance meets the constraints of the archetype. Step 2 checks the nodes first: each must
   have a code from the archetype, sit where the archetype places it, be of the right class, occur as many times as
   allowed and have the attributes the archetype requires. Then it checks the values: the patterns and lists of allowed
   texts, the language and character set of texts, the data type of each value, the code and coding scheme of coded
   values, and the unit and allowed range of quantities and of interval bounds.

Step 2 does not check whether a code exists in its coding scheme. All three instances pass both steps.

The archetype itself is checked in LinkEHR Studio 1.0.20240603, which reports it as valid.

To run the check on Windows, start one of the launchers in `4-validity-check`:

- `validate-all.cmd` - step 1, then step 2 for the instances that pass step 1;
- `validate-1-structural-rm.cmd` - step 1 only;
- `validate-2-semantic-archetype.cmd` - step 2 only.

Each launcher runs `validate.ps1`, which takes the schemas from `1-reference-model`, the archetype from `2-archetypes`
and every instance in `3-instances`. The script runs on Windows PowerShell and only reads the files.

## Updates (2026)

The 2023 version remains in the history of this repository. This version refines the structure, naming and value
constraints of the archetype and the instances, arranges the files in four folders and adds the validity check in
`4-validity-check`. The main changes concern the hierarchy of the nodes and the data types:

- `CHEMICAL_AGENTS` may repeat, one cluster per agent. It holds the CAS number of the agent as a coded value (CV) and
  its concentration in air as a physical quantity (PQ).
- `PERIODIC_MEDICAL_EXAMS` has a `BIOLOGICAL_MONITORING` cluster with the agent, the specimen, the result (PQ) and the
  reference range as an interval of physical quantities (IVLPQ).
- In instances No. 1 and No. 2, each job is in its own employment section.
- In the instances, each diagnosis is a coded value (CV) with a code from a coding scheme the archetype allows. Where no
  diagnosis is recorded, the value has the null flavor NI (no information).
- The instances record the lead exposure case from the 2023 publication: lead (CAS number 7439-92-1) at 120 μg/m³ in
  air, 55 μg/dL in blood with an upper limit of 25 μg/dL, and 0.25 μmol/L in urine with an upper limit of 0.10 μmol/L.
- As in the 2023 publication, the case is recorded in the periodic medical exams of the first job: the blood lead level
  in the fourth year of employment, and three months later the urine lead level, the diagnosis G62.2 and the conclusion
  of the occupational health service on the obligatory periodic exam. In instances No. 1 and No. 2, the periodic medical
  exams of the second job record no biological monitoring and no diagnosis.
- In the archetype, the structure type of the general practitioner cluster (`at0219`) is STRC01 (list), as in the
  instances: the cluster holds elements, not the rows of a table (STRC02).

The record component identifiers (`rc_id`) and the elements outside the case keep the placeholder values of the
generated instances: `oid_value` for identifiers, `originalText_value` for texts and generated dates.

## Licence

CC0 1.0 Universal; see [LICENSE](LICENSE). The two XML schemas are the work of IBIME, Universidad Politécnica de
Valencia, and are distributed under the Creative Commons Attribution (CC-BY) licence.
