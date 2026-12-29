# Battlefield 5G – Formal Verification Artifact

## Software Environment

- Operating System: Ubuntu 20.04
- Tamarin Prover: 1.12.0
- Maude: 3.5.1

## Running the Model

To load the Tamarin model:

    tamarin-prover Battlefield5G_Final.spthy

To automatically verify all 21 lemmas:

    tamarin-prover Battlefield5G_Final.spthy --prove

## Verification Results

The file result.txt contains the verification results for all 21 lemmas. All lemmas were successfully verified in 4.59 seconds.

Verification time may vary depending on the hardware and software environment.
