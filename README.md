# ---------------------------------------------------------
#                DRUG INTERACTION CHECKER
# ---------------------------------------------------------

# Small sample drug interaction database
drug_interactions = {
    ("aspirin", "warfarin"): "High bleeding risk. Avoid combination.",
    ("ibuprofen", "lisinopril"): "May reduce kidney function. Use caution.",
    ("paracetamol", "alcohol"): "Liver toxicity risk.",
    ("metformin", "contrast dye"): "Risk of lactic acidosis. Stop before contrast.",
    ("amoxicillin", "methotrexate"): "Increases methotrexate toxicity.",
    ("azithromycin", "statins"): "Risk of muscle damage (myopathy).",
    ("clopidogrel", "omeprazole"): "Reduces effectiveness of clopidogrel.",
    ("sertraline", "tramadol"): "Risk of serotonin syndrome.",
    ("insulin", "beta blockers"): "Masks hypoglycemia symptoms.",
    ("rifampicin", "oral contraceptives"): "Reduces contraceptive effectiveness.",
}


# ---------------------------------------------------------
# Function: Check Interaction
# ---------------------------------------------------------

def check_interaction(drug1, drug2):
    drug1 = drug1.lower()
    drug2 = drug2.lower()

    # Check dictionary in both directions
    for (a, b), warning in drug_interactions.items():
        if (drug1 == a and drug2 == b) or (drug1 == b and drug2 == a):
            return warning

    return None


# ---------------------------------------------------------
# Main Program
# ---------------------------------------------------------

print("===================================================")
print("               DRUG INTERACTION CHECKER            ")
print("===================================================")

while True:
    d1 = input("\nEnter first drug (or 'exit'): ")

    if d1.lower() == "exit":
        print("\nExiting Drug Interaction Checker. Goodbye!")
        break

    d2 = input("Enter second drug: ")

    result = check_interaction(d1, d2)

    if result:
        print(f"\n⚠️ Interaction Warning between {d1} and {d2}:")
        print(result)
    else:
        print(f"\n✔ No major interaction found between {d1} and {d2}.")# drug-interaction-checker
