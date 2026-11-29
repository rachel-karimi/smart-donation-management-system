# Visual Paradigm import workflow

The native `.vpp` file is not included: Visual Paradigm Desktop is unavailable in the authoring environment. The source diagrams are PlantUML notation for the vendor's own VPasCode workflow, not claimed native VP drawings. Rendering, import fidelity and diagram-element identity must be verified in the installed edition.

1. Open https://www.vpascode.com/ and select PlantUML.
2. Open `models/01-use-cases.puml` in a text editor, paste all content into VPasCode and inspect the preview.
3. Select Export > Send to Pipeline; sign in if prompted.
4. Open Visual Paradigm Desktop; create a new project `Smart Donation Management System v2`.
5. In Project toolbar choose Import > Visual Paradigm Pipeline, select the diagram and confirm.
6. Inspect whether individual elements are editable and relations match the source. Repeat for supported models. If a type cannot be converted faithfully (especially deployment/context/ERD or navigation), draw it natively using the source as a specification. Do not substitute a flat image for an editable model.
7. Organize logical views into Analysis, Architecture, Component Design and UX. Reuse canonical model elements across diagrams; importing separately can introduce duplicates. Assign requirement/use case IDs and descriptions from docs/01-requirements.md.
8. For phase 4, use native UX Wireframe and navigation tools; follow docs/04-ux.md. Phase 4 now has an offline prototype, PNG wireframes, content models and NSU sources in `ux/`; native recreation/import remains pending.
9. Save as `smart-donation-management-system-v2.vpp`. Export readable SVG/PNG and add them to `visual-paradigm/exports/` for GitHub. Retain model sources for version control.

Official instructions: https://www.visual-paradigm.com/features/export-diagrams-from-vpascode-to-vp-desktop/

If Pipeline is unavailable in the installed version, update to a compatible version/edition or recreate models using native tools; do not rename a source file to .vpp.

## Verification checklist
- [ ] UC-01 through UC-13 actors and system boundary
- [ ] Correct relationship multiplicities and optional campaign links
- [ ] State transitions match the requirements and allocation service
- [ ] Architecture and deployment views are clearly distinguished
- [ ] Native UX wireframes and NSU details created
- [ ] All models editable; duplicates consolidated
- [ ] Saved and reopened .vpp successfully
- [ ] SVG exports inspected
