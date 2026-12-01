# 💊 Drug Discovery Screener - Python & RDKit

A Python tool that screens molecules to predict if they can become a drug, using Lipinski's Rule of Five, TPSA and Rotatable Bonds.

## What It Does
Enter a drug name + SMILES, and it calculates Molecular Weight, LogP, H-Bond Donors & Acceptors, TPSA, Rotatable Bonds and Final Verdict: Drug-Like or Not.

## How To Use
1. Open Google Colab
2. Upload drug_screener.py and drugs.csv
3. Run - It screens all drugs automatically from CSV

## Features
- Automated screening of multiple drugs from CSV file
- Lipinski's Rule of Five validation
- TPSA and Rotatable Bonds for absorption prediction
- Error handling for invalid SMILES
- Clear Pass / Fail summary

## Example Results
- Aspirin: 0 Violations - ✅ DRUG-LIKE
- Paracetamol: 0 Violations - ✅ DRUG-LIKE
- Caffeine: 0 Violations - ✅ DRUG-LIKE
- Cyclosporine: 3 Violations - ❌ NOT DRUG-LIKE
- Paclitaxel: 4 Violations - ❌ NOT DRUG-LIKE

## Tools Used
Python, RDKit, Google Colab, GitHub
