# Vedantu_Clickable_Prototype_link

Swiggy today gates the entire app behind a single bundled "I agree to Terms & Privacy Policy" checkbox, and handles data access/correction/deletion requests manually via support tickets. Neither holds up against DPDP's requirements for itemised consent, data minimisation, and self-serve data rights.

This prototype demonstrates an alternative: layered consent (essential data bundled into one plain-language accept; everything optional shown as individual, un-pre-ticked toggles) backed by a self-serve Privacy Center where a user can view, download, correct, delete, or withdraw consent over their own data — no support ticket required.

It's a happy-path, front-end-only click-through — no backend, no real data storage, no auth. State lives in memory for the duration of the browser tab.
