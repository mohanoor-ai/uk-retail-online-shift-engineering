# Review the operating kit

| Stage | Evidence |
|---|---|
| Discovery | Verified default baseline `1b6e494a5118a08b0d12c4212be116d2274b20c0` and reviewed existing handoff, workflows and open review lines. |
| Architecture | The portfolio owner approved the kit and a draft-only batch. Retain project boundaries, existing authority and stronger controls. |
| Design | Add the handoff, pinned guide, applicable procedures and review check. Keep evidence in the owning project. |
| Build | Documentation and a lean PR check. Existing product and existing workflows unchanged. |
| Data and Integration | Use versioned source evidence and checked local pins. No live service or private data transfer. |
| Testing | 5/5 kit digests, workflow configuration and 2/2 pinned source samples passed (Python syntax, YAML parse). |
| Change Review | Await the owner's explicit decision on the exact head. |

Retain existing infrastructure code and data sources. No connection, provisioning or live ingest is part of this adoption. Review the ingestion code and service configuration without starting containers.

Business Validation, Brand Review, Launch and Deployment follow the approved scope. A later adoption merge may be reverted separately. Keep early product releases and existing review branches intact.
