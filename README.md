# Molarity Calculator

A bilingual Japanese / English static web application for laboratory molarity and reagent preparation calculations.

## Features

- Calculate required mass from molar concentration and solution volume
- Calculate molar concentration from weighed mass and solution volume
- PubChem lookup by CAS Registry Number
- CAS format and check-digit validation
- Explicit compound selection when PubChem returns multiple candidates
- PubChem metadata display: compound name, molecular weight, molecular formula, IUPAC name, and CID
- Manual/product-label molecular weight mode for salts, hydrates, solvates, or compounds not available from PubChem
- Purity / assay correction
- Configurable significant digits
- Inline validation messages
- Calculation formula display
- Explicit PubChem Search button and Enter-key search
- Japanese / English two-button language switching
- Dynamic messages and dropdown options are translated with the UI
- Compound names returned by PubChem are intentionally left untranslated

## Usage

Open `index.html` in a modern browser. For deployment, it can be hosted as a static site such as GitHub Pages.

PubChem lookup requires network access to the PubChem PUG REST API.

## Notes

PubChem metadata may differ from the molecular weight or form listed on a reagent product label. For salts, hydrates, solvates, purity, or assay-adjusted products, use the actual product information when preparing a solution.