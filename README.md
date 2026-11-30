# Nurse-Triage-System

"""
Nurse Triage Management System

Educational command-line example for practicing beginner Python concepts.
This is not a clinical tool and must not be used to make care decisions.
"""


# These example ranges are for a programming demonstration only.
# They are not clinically validated, are not age-specific, and need review
# by qualified clinicians before any real-world use.
ILLUSTRATIVE_RANGES = {
    "body_temperature": "35.0–<39.0 °C",
    "systolic_bp": "90–179 mmHg",
    "diastolic_bp": "below 120 mmHg",
    "heart_rate": "50–120 beats/min",
    "respiratory_rate": "10–24 breaths/min",
    "oxygen_saturation": "92–100%",
}

SAFETY_WARNING = (
    "EDUCATIONAL PROTOTYPE ONLY — not clinically validated and not for "
    "medical decision-making. Nurses must use professional judgment and "
    "approved hospital triage protocols. A normal reading never cancels a "
    "serious symptom or emergency warning sign."
)


class Patient:
    """Store the details and vital signs for one registered patient."""

    def __init__(
        self,
        patient_id,
        name,
        age,
        body_temperature,
        systolic_bp,
        diastolic_bp,
        heart_rate,
        respiratory_rate,
        oxygen_saturation,
        symptoms,
        serious_warning_signs,
    ):
        self.patient_id = patient_id
        self.name = name
        self.age = age

        # A dictionary keeps each vital sign together with a clear label.
        self.vital_signs = {
            "body_temperature": body_temperature,
            "systolic_bp": systolic_bp,
            "diastolic_bp": diastolic_bp,
            "heart_rate": heart_rate,
            "respiratory_rate": respiratory_rate,
            "oxygen_saturation": oxygen_saturation,
        }

        self.symptoms = symptoms
        self.serious_warning_signs = serious_warning_signs
        self.assessment = None


def read_non_empty_text(prompt):
    """Ask until the user enters text that is not blank."""
    while True:
        answer = input(prompt).strip()
        if answer:
            return answer
        print("Please enter a value.")


def read_integer(prompt, minimum=0, maximum=None):
    """Read a whole number and repeat the question if it is invalid."""
    while True:
        answer = input(prompt).strip()
        try:
            number = int(answer)
        except ValueError:
            print("Please enter a whole number.")
            continue

        if number < minimum:
            print(f"Please enter a number of at least {minimum}.")
        elif maximum is not None and number > maximum:
            print(f"Please enter a number no greater than {maximum}.")
        else:
            return number


def read_positive_decimal(prompt):
    """Read a positive number that may include a decimal point."""
    while True:
        answer = input(prompt).strip()
        try:
            number = float(answer)
        except ValueError:
            print("Please enter a number, such as 37.2.")
            continue

        if number <= 0:
            print("Please enter a number greater than zero.")
        else:
            return number


def read_yes_no(prompt):
    """Return True for yes and False for no."""
    while True:
        answer = input(prompt).strip().lower()
        if answer in ("y", "yes"):
            return True
        elif answer in ("n", "no"):
            return False
        else:
            print("Please enter y for yes or n for no.")


def find_patient(patients, patient_id):
    """Find a patient by ID, or return None if there is no match."""
    for patient in patients:
        if patient.patient_id.lower() == patient_id.lower():
            return patient
    return None


def register_patient(patients):
    """Collect patient details and add a Patient object to the list."""
    print("\n--- Register a new patient ---")

    while True:
        patient_id = read_non_empty_text("Patient ID: ")
        if find_patient(patients, patient_id) is None:
            break
        print("That patient ID is already in use. Please enter a different ID.")

    name = read_non_empty_text("Patient name: ")
    age = read_integer("Age in years: ")

    print("\nEnter the recorded vital signs:")
    body_temperature = read_positive_decimal("Body temperature (°C): ")
    systolic_bp = read_integer("Systolic blood pressure (mmHg): ", minimum=1)
    diastolic_bp = read_integer("Diastolic blood pressure (mmHg): ", minimum=1)
    heart_rate = read_integer("Heart rate (beats per minute): ", minimum=1)
    respiratory_rate = read_integer("Respiratory rate (breaths per minute): ", minimum=1)
    oxygen_saturation = read_integer(
        "Oxygen saturation (0–100%): ", minimum=0, maximum=100
    )
    symptoms = read_non_empty_text("Symptoms (write 'none reported' if none): ")

    # This explicit question is important: concerning symptoms must not be
    # dismissed just because the example vital-sign ranges look normal.
    serious_warning_signs = read_yes_no(
        "Is there a serious symptom or emergency warning sign? (y/n): "
    )
    if serious_warning_signs:
        print(
            "\nIMPORTANT: A serious concern was reported. Do not wait for this "
            "prototype; follow approved triage protocols and professional judgment."
        )

    patient = Patient(
        patient_id=patient_id,
        name=name,
        age=age,
        body_temperature=body_temperature,
        systolic_bp=systolic_bp,
        diastolic_bp=diastolic_bp,
        heart_rate=heart_rate,
        respiratory_rate=respiratory_rate,
        oxygen_saturation=oxygen_saturation,
        symptoms=symptoms,
        serious_warning_signs=serious_warning_signs,
    )
    patients.append(patient)
    print(f"\nPatient {patient.patient_id} was registered.")
    print("Use menu option 2 to view an educational assessment.")


def assess_vital_signs(patient):
    """
    Compare readings with illustrative ranges and return a result dictionary.

    This example deliberately gives a nurse-reported serious warning sign
    priority over the vital-sign comparison. It does not diagnose or decide
    whether a patient is safe.
    """
    vital_signs = patient.vital_signs
    alerts = []

    # Each if statement demonstrates a simple comparison with an example range.
    if vital_signs["body_temperature"] < 35.0:
        alerts.append("Body temperature is below the illustrative example range.")
    elif vital_signs["body_temperature"] >= 39.0:
        alerts.append("Body temperature is above the illustrative example range.")

    if vital_signs["systolic_bp"] < 90:
        alerts.append("Systolic blood pressure is below the illustrative example range.")
    elif vital_signs["systolic_bp"] >= 180:
        alerts.append("Systolic blood pressure is above the illustrative example range.")

    if vital_signs["diastolic_bp"] >= 120:
        alerts.append("Diastolic blood pressure is above the illustrative example range.")

    if vital_signs["heart_rate"] < 50:
        alerts.append("Heart rate is below the illustrative example range.")
    elif vital_signs["heart_rate"] > 120:
        alerts.append("Heart rate is above the illustrative example range.")

    if vital_signs["respiratory_rate"] < 10:
        alerts.append("Respiratory rate is below the illustrative example range.")
    elif vital_signs["respiratory_rate"] > 24:
        alerts.append("Respiratory rate is above the illustrative example range.")

    if vital_signs["oxygen_saturation"] < 92:
        alerts.append("Oxygen saturation is below the illustrative example range.")

    # if/elif/else demonstrates how this educational example groups results.
    # These labels are not a clinically validated triage scale.
    if patient.serious_warning_signs:
        priority = "RED"
        explanation = (
            "A serious concern was reported. Normal readings cannot cancel it; "
            "follow approved protocols and professional judgment."
        )
    elif len(alerts) >= 2:
        priority = "RED"
        explanation = "Two or more example readings are outside the sample ranges."
    elif len(alerts) == 1:
        priority = "YELLOW"
        explanation = "One example reading is outside a sample range."
    else:
        priority = "GREEN"
        explanation = (
            "No sample-range alert was recorded. This does not mean the patient "
            "is safe or that care can be delayed."
        )

    return {
        "priority": priority,
        "alerts": alerts,
        "explanation": explanation,
    }


def format_vital_signs(vital_signs):
    """Make the vital-sign dictionary easier to read on screen."""
    return (
        f"Temperature: {vital_signs['body_temperature']:.1f} °C | "
        f"Blood pressure: {vital_signs['systolic_bp']}/"
        f"{vital_signs['diastolic_bp']} mmHg | "
        f"Heart rate: {vital_signs['heart_rate']} beats/min | "
        f"Respiratory rate: {vital_signs['respiratory_rate']} breaths/min | "
        f"Oxygen saturation: {vital_signs['oxygen_saturation']}%"
    )


def show_summary(patients):
    """Print the number of patients in each educational category."""
    priority_counts = {"RED": 0, "YELLOW": 0, "GREEN": 0}
    not_assessed_count = 0

    # The loop visits each Patient object and counts its latest assessment.
    for patient in patients:
        if patient.assessment is None:
            not_assessed_count += 1
        else:
            priority = patient.assessment["priority"]
            priority_counts[priority] += 1

    print("\n--- Patient summary ---")
    print(f"Total registered patients: {len(patients)}")
    print(f"RED educational flags: {priority_counts['RED']}")
    print(f"YELLOW educational flags: {priority_counts['YELLOW']}")
    print(f"GREEN educational flags: {priority_counts['GREEN']}")
    print(f"Not assessed yet: {not_assessed_count}")


def show_patient_details(patient):
    """Print a patient's information, readings, and latest assessment."""
    print(f"\nPatient ID: {patient.patient_id}")
    print(f"Name: {patient.name}")
    print(f"Age: {patient.age}")
    print(format_vital_signs(patient.vital_signs))
    print(f"Symptoms: {patient.symptoms}")
    print(
        "Serious symptom / emergency warning sign reported: "
        f"{'Yes' if patient.serious_warning_signs else 'No'}"
    )

    if patient.assessment is None:
        print("Suggested priority: Not assessed yet")
    else:
        print(f"Suggested priority (educational example): {patient.assessment['priority']}")
        print(f"Reason: {patient.assessment['explanation']}")
        if patient.assessment["alerts"]:
            print("Abnormal example readings / warning alerts:")
            for alert in patient.assessment["alerts"]:
                print(f"  - {alert}")
        else:
            print("Abnormal example readings: None recorded")


def assess_patient_menu(patients):
    """Find a registered patient and assess the readings already entered."""
    if not patients:
        print("\nThere are no registered patients to assess.")
        return

    patient_id = input("\nEnter the patient ID to assess: ").strip()
    patient = find_patient(patients, patient_id)

    if patient is None:
        print("No patient was found with that ID.")
        return

    patient.assessment = assess_vital_signs(patient)
    print(f"\nAssessment for {patient.name} (ID: {patient.patient_id})")
    show_patient_details(patient)
    print(f"\n{SAFETY_WARNING}")


def view_all_patients(patients):
    """Show the summary and the details for every registered patient."""
    show_summary(patients)

    if not patients:
        print("No patients have been registered.")
        return

    for patient in patients:
        show_patient_details(patient)

    print(f"\n{SAFETY_WARNING}")


def view_patients_by_priority(patients):
    """Show assessed patients grouped by educational priority label."""
    if not patients:
        print("\nNo patients have been registered.")
        return

    # Each key in this dictionary points to a list of Patient objects.
    patients_by_priority = {
        "RED": [],
        "YELLOW": [],
        "GREEN": [],
        "NOT ASSESSED": [],
    }

    for patient in patients:
        if patient.assessment is None:
            patients_by_priority["NOT ASSESSED"].append(patient)
        else:
            priority = patient.assessment["priority"]
            patients_by_priority[priority].append(patient)

    print("\n--- Patients by educational priority ---")
    for priority in ("RED", "YELLOW", "GREEN", "NOT ASSESSED"):
        print(f"\n{priority}: {len(patients_by_priority[priority])} patient(s)")
        for patient in patients_by_priority[priority]:
            print(f"  - ID: {patient.patient_id} | Name: {patient.name}")

    print(f"\n{SAFETY_WARNING}")


def show_menu():
    """Display the main menu choices."""
    print("\n=== Nurse Triage Management System ===")
    print(SAFETY_WARNING)
    print("\n1. Register a new patient")
    print("2. Assess patient vital signs")
    print("3. View all patients")
    print("4. View patients according to priority")
    print("5. Exit the system")


def main():
    """Run the menu until the user chooses to exit."""
    patients = []  # A list holds all Patient objects for this session.

    while True:
        show_menu()
        choice = input("\nChoose an option (1–5): ").strip()

        if choice == "1":
            register_patient(patients)
        elif choice == "2":
            assess_patient_menu(patients)
        elif choice == "3":
            view_all_patients(patients)
        elif choice == "4":
            view_patients_by_priority(patients)
        elif choice == "5":
            print("\nExiting the educational prototype.")
            print("Patient records are kept in memory only and will not be saved.")
            break
        else:
            print("Please choose a number from 1 to 5.")


if __name__ == "__main__":
    main()
