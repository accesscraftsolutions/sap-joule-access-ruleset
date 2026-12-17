# SAP Joule access ruleset

A ruleset for answering one question on SAP S/4HANA Cloud Private Edition: **who could do what through Joule, and who would hold a segregation-of-duties conflict through it?**

When Joule acts on behalf of a signed-in user, the user's identity is passed to the SAP system and the user's own authorizations decide what happens. SAP's reference architecture describes Joule calling the API "in the name of the user" (principal propagation) and receiving "a response based on the user access" ([SAP Architecture Center, Identity and Access Management for SAP Joule](https://architecture.learning.sap.com/docs/ref-arch/ea5d4f)). So when a user asks Joule to create a supplier or post a payment, the usual authorization checks apply to that user. In that case Joule access is ordinary access through a new door: the services behind each Joule capability, and the authorization objects those services check. This ruleset writes that down in a form an access-risk analysis can use.

**Scope.** The ruleset covers that case only: Joule acting for a signed-in user, with principal propagation set up as SAP describes. It does not cover agents that run under their own identity without a user session, or integrations that reach the system through a technical user; their access is that identity's access and needs its own review.

Version 2026-12-17. Published by [AccessCraft Solutions](https://accesscraftsolutions.com).

## What is in it

| | Count |
|---|---|
| Functions | 79 |
| of which Joule capabilities that change data | 64 |
| of which classic SoD functions carried out through Joule | 15 |
| Risks | 92 |
| of which segregation-of-duties conflicts through Joule | 23 |
| of which capability entries ("who can do this through Joule") | 69 |
| OData services covered | 85 |
| Actions (function and service pairs) | 148 |

By business process: Order to Cash 31 functions, Procure to Pay 26, Materials, Inventory and Operations 10, Finance and Controlling 9, System Administration 3.

Examples of the SoD risks:

| Risk | Level | Description |
|---|---|---|
| `ACR_P2P_012_J` | High | Via Joule: Change supplier bank details and start the payment run |
| `ACR_P2P_010_J` | High | Via Joule: Create or change a supplier and pay it by hand |
| `ACR_P2P_003_J` | Medium | Via Joule: Create a supplier and place purchase orders with it |

## How it was built

1. **Capabilities.** Taken from SAP's Joule capabilities guide for S/4HANA Cloud Private Edition. Only capabilities that create, change or post data are in the ruleset; display-only capabilities are left out.
2. **Services.** Each capability is mapped to the OData services it calls.
3. **Authorization objects and values.** For each service, the objects and values that SAP's own authorization proposals (SU24) list for it, without display activities.
4. **Risks.** Two layers:
   - a **capability entry** per data-changing capability, which reports who can carry it out through Joule;
   - **SoD risks**, where both sides of a conflict can be carried out through Joule.

A function matches a user only when the user holds the service **and** the authorization values. Holding the service alone is not counted as being able to do the task.

## How sure each entry is

Every action in `joule-access-ruleset.json` carries a `values` label that says where its authorization values come from:

| Label | Actions | Meaning |
|---|---|---|
| `confirmed` | 121 | SAP's authorization proposals list this object and value for this service |
| `confirmed for a comparable service` | 22 | The service was not in the system used for checking; the values are those proposed for the closest service that was |
| `assumed` | 1 | Chosen by analogy; not confirmed (`API_CONSIGNMENTORDER`) |
| `service only` | 4 | No authorization values found; the entry reports who holds the service |

The five entries that are not confirmed need the authorization proposals of a 2025-release system to settle.

## The files

**`joule-access-ruleset.json`**: the whole ruleset in one file. Functions with their capability name, the section of SAP's guide, their services and authorization rows (`o` object, `f` field, `lo` / `hi` value, `c` condition); risks with level, business process, short and long description, and the functions that make them up.

**`ruleset/`**: the same content as nine tab-separated text files, one topic per file:

| File | Content |
|---|---|
| `Ruleset List.TXT` | The ruleset's ID and name |
| `Business Process List.TXT` | Business processes |
| `Business Function List.TXT` | Functions |
| `Function Business Process Maping.TXT` | Function to business process |
| `Funtion Tcode Mapping.TXT` | Function to action; a service is written `[SVC]NAME` |
| `Function to Auth Object Mapping.TXT` | Authorization object, field and value per function and action |
| `Risk Description.TXT` | Risk short and long descriptions |
| `Risk Mapping to Functions.TXT` | The functions of each risk, with level and type |
| `Risk to Ruleset Mapping.TXT` | Risk to ruleset |

The file names are kept exactly as an access-risk tool expects them, including their spelling.

### Reading the IDs

- `ACJ_<area>_nn`: a classic function carried out through Joule.
- `ACJ_<area>_Cnn`: a Joule capability.
- `ACR_<area>_nnn_J`: an SoD risk through Joule.
- `ACS_<area>_nnn_J`, `ACS_<area>_Cnnn_J`: a capability entry.
- Areas: `P2P`, `O2C`, `FIN`, `OPS`, `SYS`. An SoD risk whose two functions come from different areas has `X` in its ID; its business process is the one of its two areas where the damage lands.

### Reading the conditions

In the authorization rows, `OR` rows for the same object and field mean any one value is enough; `AND` rows must all hold. A marker such as `AND@1` or `OR@2` groups rows into alternatives: at least one alternative must hold completely.

## Using it

- **With your own analysis:** resolve each `[SVC]` service name to the hash values stored in role authorizations (object `S_SERVICE`), check which roles hold the service, then check the authorization rows against the same roles.
- **With the AccessCraft SoD Analyzer:** this ruleset is built in. The Joule Access screen runs it against your role and user extracts and shows who has Joule access, through which roles, and who would hold a conflict. A free demo is at [accesscraftsolutions.com](https://accesscraftsolutions.com).

## What it does not do

- It covers S/4HANA Cloud Private Edition as described in SAP's guide at the date above. New capabilities appear with each release.
- It does not cover agents that act under their own identity, or access through a technical user (see Scope above).
- It says who **could** act through Joule with their current authorizations. It does not say whether Joule is switched on for a user, or whether anyone did.
- Organisational values (company code, plant and so on) are not part of the rules.
- A ruleset is a starting point. Review the risks and levels against your own processes before you rely on the results.

## Terms

See [LICENSE.md](LICENSE.md). In short: free to use and adapt for analysing SAP systems, with attribution; not for resale or for inclusion in a competing product; no warranty.

SAP, S/4HANA and Joule are trademarks or registered trademarks of SAP SE. AccessCraft Solutions is an independent provider and is not affiliated with SAP SE.

Questions and corrections: contact@accesscraftsolutions.com
