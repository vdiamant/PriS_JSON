# PriS JSON templates and Career Office examples

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25660236.svg)](https://doi.org/10.5281/zenodo.25660236)

Section 7.3 of the PriS retrospective illustrates how to record a privacy requirement and a Privacy Process Pattern in JSON. In the Career Office example, graduates return questionnaires. The requirement concerns anonymity when collecting responses (P4.3). The pattern describes ways to support anonymity and the trade-offs involved.

## Where to start

All paths below are relative to [pris-json/](pris-json/).

| Article | Files | Purpose |
| --- | --- | --- |
| Listings 1 and 2 | [Templates](pris-json/templates/) | Read the field names and placeholders. These are outlines, not populated records. |
| Listing 3 | [Requirement](pris-json/examples/career-office/anonymity-P4.3.requirement.json) | Trace the requirement to goal G3.3, process P4.3 and candidate privacy-enhancing technologies (PETs). |
| Listing 4 | [Pattern](pris-json/examples/career-office/anonymity.pattern.json) | Compare those PETs with the implementation techniques listed by category. |

The [requirement schema](pris-json/schema/pris-privacy-requirement.schema.json) and [pattern schema](pris-json/schema/pris-privacy-process-pattern.schema.json) use JSON Schema Draft 2020-12.

## Reading the numbered options

Each key of the form `Option N` names one alternative. Its value is the name of a PET or implementation technique. In Listings 1 and 2, `Option ...` and `Option n` are placeholders. In a populated record, use only numbered keys, as in the PET field in Listing 3.

```json
{
  "Option 1": "Crowds",
  "Option 2": "Onion Routing",
  "Option 3": "Tor",
  "Option 4": "GAP Protocol"
}
```

The numbers distinguish alternatives within one object. They do not indicate preference or effectiveness. In Listing 4, numbering starts again at 1 for each category of implementation techniques. For instance, the first option in the second category is “Spyware detection and removal”.

The schemas check the form of each key. The Python validator also checks that numbering starts at 1 and has no gaps. A record with only `Option 1` and `Option 3` fails that check.

## Run the checks

From the repository root, run the following commands with Python 3.12.

```sh
cd pris-json
python -m pip install -r requirements.txt
python tools/validate.py --strict
python tests/run_tests.py
```

To check your own records, use the suffixes `.requirement.json` and `.pattern.json`. From the same directory, run `python tools/validate.py my-models/` with the path to your folder. Include the corresponding pattern in the same run to check whether each PET in the requirement appears among the pattern's implementation techniques.

The schemas check required fields, the nine PriS privacy properties and AND/OR decomposition values. The [validator](pris-json/tools/validate.py) also checks option numbering and rejects a pattern that lists itself as related. With `--strict`, warnings also cause the run to fail. The [tests](pris-json/tests/) include deliberately invalid records.

Passing these checks does not establish that a technology will protect anonymity in a particular deployment.

## Sources and scope

The [PriS method (Kalloniatis et al., 2008)](https://doi.org/10.1007/s00766-008-0067-3) links privacy requirements to organisational goals and processes. The templates and the illustrative reconstruction of the Anonymity pattern draw on [Diamantopoulou et al. (2017)](https://doi.org/10.1007/978-3-319-58469-0_33). The Career Office requirement adapts the example in [Kalloniatis (2017)](https://doi.org/10.1108/ICS-06-2016-0044).

The schemas, validator and tests were developed for the retrospective. The archive excludes the original PriS-Tool source code and native editable BPMN files.

## Citation

Kalloniatis, C., Diamantopoulou, V., Kavakli, E., & Gritzalis, S. (2026). *PriS JSON Templates, Schemas and Validation Tools* (v1.0.0) [Software]. Zenodo. https://doi.org/10.5281/zenodo.25660236

## License

The [MIT License](pris-json/LICENSE) covers the original schemas, validator and tests. The templates and examples draw on the publications cited above. The MIT grant does not extend to third-party material in those publications.
