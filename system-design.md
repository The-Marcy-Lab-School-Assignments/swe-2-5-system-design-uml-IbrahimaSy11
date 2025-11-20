# System Design

- Loom Link: https://www.loom.com/share/8ff2de7738ba4228924c8cc22d48be5b
- UML Diagram: https://lucid.app/lucidchart/dc494b89-fbca-4592-adb8-3bc627fbd71a/edit?viewport_loc=74%2C-824%2C2819%2C1487%2C0_0&invitationId=inv_4a901d86-96bc-4a9f-83cf-61b72e18fad8

## Notes:

I was tasked to create a Doctor's Appointment Management system using design-uml
Inside the UML, we need multiple diagrams of classes:

A doctor manages 0 or more appointments
1class Doctor {
constructor(id, name, specialty) {
this.id = id; // String
this.name = name; // String
this.specialty = specialty; // String
this.availableSlots = []; // Array<DateTime>
}

    addAvailableSlot(slot) { }            // adds a new time slot
    removeAvailableSlot(slot) { }         // removes a time slot
    getAvailableSlots() { }               // returns all slots

}

---

A patient books 0 or more appointments
2class Patient {
constructor(id, name, dateOfBirth) {
this.id = id; // String
this.name = name; // String
this.dateOfBirth = dateOfBirth; // Date
this.appointments = []; // Array<Appointment>
}

    bookAppointment(doctor, slot) { }       // create appointment with doctor
    cancelAppointment(appointmentId) { }    // cancel an appointment

}

---

Each appointment references exactly 1 doctor.
3class Appointment {
constructor(id, doctor, patient, time) {
this.id = id; // String
this.doctor = doctor; // Doctor
this.patient = patient; // Patient
this.time = time; // DateTime
this.status = "scheduled"; // String
}

    setStatus(newStatus) { }               // update appointment status

}
