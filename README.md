✅ drugs.csv created!
=== SCREENING FROM CSV FILE ===
Aspirin | Violations: 0 | ✅ DRUG-LIKE
Paracetamol | Violations: 0 | ✅ DRUG-LIKE
...
Cyclosporine | Violations: 3 | ❌ NOT DRUG-LIKE
Paclitaxel | Violations: 4 | ❌ NOT DRUG-LIKE

FINAL: 8 Passed ✅ | 2 Failed ❌

## CSV Screening
Moved drug library to drugs.csv. Code now reads from file, so 100 drugs can be added without changing code. Result: 8 Passed | 2 Failed.

Name,SMILES
Aspirin,CC(=O)OC1=CC=CC=C1C(=O)O
Paracetamol,CC(=O)NC1=CC=C(O)C=C1
Caffeine,CN1C=NC2=C1C(=O)N(C(=O)N2C)C
Ibuprofen,CC(C)CC1=CC=C(C=C1)C(C)C(=O)O
Metformin,CN(C)C(=N)NC(=N)N
Vitamin C,C(C(C1C(=C(C(=O)O1)O)O)O)O)O
Cetirizine,C1CN(CCN1CCOCC(=O)O)C(C2=CC=CC=C2)C3=CC=C(C=C3)Cl
Amoxicillin,CC1(C)SC2C(NC(=O)C(N)C3=CC=C(O)C=C3)C(=O)N2C1C(=O)O
Cyclosporine,CC[C@H]1C(=O)N(CC)C(=O)N(C)C(=O)C(C)C(C)C(=O)N(C)C(=O)C(C)C(=O)N(C)C(=O)C(C)C(C)CC(C)C(=O)N(C)C(=O)NC(=O)N(C)C(=O)C(C)C(=O)N(C)C(=O)C(C)C(=O)N1C
Paclitaxel,CC1=C2C(C(=O)C3(C(CC4C(C3C(C(C2(C)C)(CC1OC(=O)C(C(C5=CC=CC=C5)NC(=O)C6=CC=CC=C6)O)O)OC(=O)C7=CC=CC=C7)(CO4)OC(=O)C)O)C)OC(=O)C
