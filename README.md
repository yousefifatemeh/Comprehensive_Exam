
> **Prof. Motallebzadeh:** "What is the current screening sequence, and what will the new one be? What will change for the clinician?"

**My answer**

Right now, most babies are screened in the first days after birth with OAE. If they fail, they're usually tested again, and if they still fail, they get an AABR test. The issue is that at birth the ear canal and middle ear often still have vernix and amniotic fluid in them, so a baby with a perfectly normal inner ear can fail just because the sound is blocked. OAE can't tell us why it failed, and that's why we end up with about ten referrals for every baby who really has a permanent hearing loss.

The way I see the new sequence, we don't replace OAE. We add a quick immittance or tympanometry measurement that tells us about the middle ear, and a trained model interprets it, because these curves are really hard to read in newborns. If the model says there's fluid in the middle ear, the device can adjust the OAE decision instead of referring the baby.

For the clinician, I think the main change is not in how they do the test, since it would be used much like today's devices, but in how much they can trust the result. There should be far fewer false referrals (up to five times fewer) so fewer unnecessary follow-ups and less stress for parents. And at follow-up, they would have some indication of whether the problem is in the middle ear or the inner ear, which today's tests can't really give them. Our part in this is building that model, trained on finite-element simulations of the middle ear.


> **Prof. Funnell:** "What is the relationship between the gerbil work and newborns?"

**My answer**

The measurements we need, vibrations at several points on the eardrum under pressure, can't be made in newborns, and newborn cadaver ears aren't available. The gerbil is a good substitute, because the eardrum is large and easy to reach, its hearing range covers most of ours, it's inexpensive, and the overall structure of its ear is similar to both newborn and adult human ears.

> **Prof. Funnell:** "What is the relationship between the multipoint gerbil measurements and the clinical measurements?"

**My answer**

The clinical measurement, acoustic admittance, only gives an average of how the whole eardrum moves, while the multipoint measurements show how different parts of the eardrum actually move to produce that average. In our experiments both are measured at the same time in the same ear, a clinical tympanometer applies the pressure sweeps and records admittance, while the laser vibrometer measures the vibrations at each point. This gives the finite-element models of the middle ear a much stronger test, because they have to match both the clinical measurement and the detailed vibration pattern. In the clinic only the admittance will be available, so the multipoint data are not an input for diagnosis, they are there to validate the finite-element model that we use to generate the training data for the neural network.








