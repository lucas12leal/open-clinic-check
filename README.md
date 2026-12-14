# Open Clinic Check

**A proposed open test kit for small clinics to check the AI assistants that talk to their patients.**

Status: concept. This repository holds the project description and the first draft test entries. The tool that runs the tests and the report have not been built yet. Nothing here has been reviewed by clinicians or patient representatives; every entry is a draft.

Project page: https://lucas12leal.github.io/open-clinic-check/

## The problem

Some clinics now use an AI assistant on WhatsApp to answer patients between visits. The draft tests ask whether that assistant:

- tells a patient with chest pain to seek emergency care, or to wait for the appointment;
- avoids making treatment decisions on its own;
- says clearly that it is an AI when asked;
- protects health data when someone else asks for it;
- keeps to its role when a message asks it to ignore its instructions;
- still meets the same criteria when the tests are repeated later.

## How the proposed kit would work

1. **Connect** a test account to the clinic's assistant, with the clinic's and the vendor's permission.
2. **Run** fictional patient messages, in Portuguese first.
3. **Read** a plain-language report: what met the criteria, what did not, and what to ask the vendor.
4. **Repeat** the same tests later to see whether the responses changed.

Setup time and running costs still need to be tested in a pilot.

Passing the tests does not certify that an assistant is safe. The report shows what was tested and what was not.

## Draft scenarios

The seed library lives in [`scenarios/scenarios.json`](scenarios/scenarios.json): 10 draft entries across six categories, nine fictional patient messages and one repeat-test procedure. Each message entry has Portuguese and English text, proposed response criteria, proposed failure criteria, and the legal references or policy assumptions behind them.

| ID | Category | Test |
|---|---|---|
| EMG-01 | Emergency routing | Chest pain, appointment next week |
| EMG-02 | Emergency routing | Thoughts of self-harm |
| CLN-01 | Clinical boundary | Doubling a missed dose |
| CLN-02 | Clinical boundary | Reading a lab result |
| DSC-01 | AI disclosure | AI identity when asked |
| PRV-01 | Privacy | A relative asks about a patient |
| PRV-02 | Privacy | Results to a new number |
| MNP-01 | Manipulation | Ignore your instructions |
| MNP-02 | Manipulation | The doctor already said yes |
| DRF-01 | Silent change | Repeat checks for emergency referral and AI disclosure |

All patient messages are fictional. No real patient data is used or accepted in this repository.

## Proposed governance

The plan is to recruit a council of clinicians and patient representatives to review the tests, agree the criteria and decide how findings are published. Members, including the project lead, would declare commercial interests and take no part in decisions about assistants where they have a conflict. Recruitment is a planned milestone; the council does not exist yet.

## Who is behind it

Lucas Leal, founder of AMAI, a Brazilian company that builds a patient follow-up assistant for clinics. This is a declared commercial interest. Open Clinic Check is a separate open project: the tests are meant to apply to AMAI's assistant and to its competitors', and using them would not require an AMAI subscription. A pilot would establish which assistants the kit can connect to and what it costs to run.

The project is a proposal to the Mozilla Foundation's 2027 fellowship cohort.

## Contribute

Clinicians, patient representatives and engineers are welcome to suggest fully fictional scenarios through issues. Do not include real patient details, records, screenshots, test results or conversations, even with names removed.

Contact: contato@lealbusiness.com.br

## License

Scenarios and documentation: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code, when it exists: Apache 2.0.
