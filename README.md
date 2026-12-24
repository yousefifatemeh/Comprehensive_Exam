### Current and proposed screening sequence, and what changes for the clinician

> **Prof. Motallebzadeh:** "What is the current screening sequence, and what will the new one be? What will change for the clinician?"

**My answer**

**What happens now.** Babies are screened in the hospital in the first few days after birth, usually with OAE first. A probe in the ear canal plays sounds, and a healthy inner ear sends back a very weak sound that the probe records. If it doesn't come back, the baby fails. The test is often repeated, and if the baby fails again, an AABR test is done with electrodes on the head. The goal is to screen by 1 month, diagnose by 3 months and treat by 6 months.

**The problem.** Right after birth, the ear canal and middle ear often still contain vernix, mesenchyme and amniotic fluid, which block part of the sound. So a baby with a normal inner ear can fail OAE. The test can't tell us why the response is missing: temporary fluid in the middle ear, or a permanent problem in the inner ear. As a result, about 2 % of babies are referred, while only about 2 in 1000 have a permanent hearing loss, so roughly ten babies are referred for every true case.

**What we want to change.** We keep OAE and add one more measurement in the same visit: immittance or tympanometry, which shows how the ear responds to sound and, in tympanometry, to changes in air pressure. Fluid behind the eardrum changes the shape of this curve, but these curves are very hard to read in newborns. So a trained model interprets them. If it finds fluid, the OAE fail is probably caused by the fluid, and the device adjusts the decision instead of referring the baby.

**What changes for the clinician.** For the screener, the device would be used almost the same way as today; what changes is a more reliable result. The grant estimates false positives could drop by a factor of five or more, without much extra cost and without missing real hearing loss. That means fewer unnecessary follow-ups, less pressure on audiology and less stress for parents. At follow-up, today's behavioural tests can't tell a middle-ear (conductive) problem from an inner-ear (sensorineural) one, so pointing to a middle-ear cause should make diagnosis easier and faster.

**Where our work fits.** We are building this interpretation step. Our model takes the measured curve and estimates the middle-ear properties, such as eardrum stiffness or damping, as probability distributions, so the clinician sees both the likely value and how sure we are. A classifier on top can turn this into a simple answer like "middle-ear fluid likely". Because we don't have thousands of real ears with known properties, we train on virtual ears simulated with a finite-element model of the middle ear.

