

## Prof. Motallebzadeh

### What is the current screening sequence, and what will the new one be? What will change for the clinician?

Right now, most babies are screened in the first days after birth with OAE. If they fail, they're usually tested again, and if they still fail, they get an AABR test. The issue is that at birth the ear canal and middle ear often still have vernix and amniotic fluid in them, so a baby with a perfectly normal inner ear can fail just because the sound is blocked. OAE can't tell us why it failed, and that's why we end up with about ten referrals for every baby who really has a permanent hearing loss.

The way I see the new sequence, we don't replace OAE. We add a quick immittance or tympanometry measurement that tells us about the middle ear, and a trained model interprets it, because these curves are really hard to read in newborns. If the model says there's fluid in the middle ear, the device can adjust the OAE decision instead of referring the baby.

For the clinician, I think the main change is not in how they do the test, since it would be used much like today's devices, but in how much they can trust the result. There should be far fewer false referrals (up to five times fewer), so fewer unnecessary follow-ups and less stress for parents. And at follow-up, they would have some indication of whether the problem is in the middle ear or the inner ear, which today's tests can't really give them. Our part in this is building that model, trained on finite-element simulations of the middle ear.

---

## Prof. Funnell

### What is the relationship between the gerbil work and newborns?

The measurements we need, vibrations at several points on the eardrum under pressure, can't be made in newborns, and newborn cadaver ears aren't available. The gerbil is a good substitute, because the eardrum is large and easy to reach, its hearing range covers most of ours, it's inexpensive, and the overall structure of its ear is similar to both newborn and adult human ears.

### What is the relationship between the multipoint gerbil measurements and the clinical measurements?

The clinical measurement, acoustic admittance, only gives an average of how the whole eardrum moves, while the multipoint measurements show how different parts of the eardrum actually move to produce that average. In our experiments both are measured at the same time in the same ear: a clinical tympanometer applies the pressure sweeps and records admittance, while the laser vibrometer measures the vibrations at points marked with small reflective beads. Because the eardrum moves as the pressure changes, the beads have to be tracked automatically during the sweep, which is what Hanieh is working on. Having both measurements in the same ear gives the finite-element models of the middle ear a much stronger test, because they have to match both the clinical measurement and the detailed vibration pattern. In the clinic only the admittance will be available, so the multipoint data are not an input for diagnosis; they are there to validate the finite-element model that we use to generate the training data for the neural network.

### How will ground truth be obtained in the gerbil experiments?

In the gerbil experiments we get ground truth in two ways. First, for the condition of the ear: we create the conditions ourselves, so we know exactly what each ear has. Besides normal ears, we inject fluid into the middle ear in four known amounts, from a quarter full to completely full, fix ligaments with glue, or disarticulate the incudostapedial joint. Second, for the anatomy: after each experiment, a micro-CT scan, and in some ears nano-CT or histology, records the geometry of that ear, the exact positions of the measurement beads and any structural intervention. What we can't measure directly is the material properties, such as the stiffness of each tissue; those are known exactly only in simulated data. So the network is first tested on simulations, where all parameters are known, and then on the real ears, where it has to identify the known condition.

### How will the finite-element model be validated, and by whom?

The modelling is Aim 2, so it's done mainly by the modelling student, with Prof. Funnell and Prof. Motallebzadeh. First, the models are checked numerically by solving them in two different solvers, FEBio and Code_Aster. Then they're compared with measured data, both earlier gerbil results and the new pressurized measurements from Aim 1. Because resonances shift between ears, the comparison isn't done on average curves but on individual ears and on features such as resonance frequency, and the target is that the model's features fall between the 5th and 95th percentiles of the measurements. A stronger test is to fit the model in one condition and check whether it predicts another. Our work in Aim 3 adds one more check: if a network trained on the model's simulations correctly identifies the known conditions in real gerbil ears, that also supports the model.

### What will each student do?

The project has three aims, with one student leading each. Aim 1 is the experimental work, which Hanieh is doing: measuring eardrum vibrations at several points in gerbils while the static pressure is swept, in normal ears and in ears with fluid, fixed ligaments or a disarticulated joint, followed by micro-CT. Aim 2 is the modelling, done by Student 2: building and validating nonlinear viscoelastic finite-element models of the gerbil middle ear, including those conditions. I'm working on Aim 3, using the finite-element models to generate simulated data, training neural networks for simulation-based inference, adapting them to the real gerbil data with transfer learning, and testing whether they can identify the known conditions. The aims depend on each other, since the models are validated against the experiments and the networks are trained on the models and tested on the experiments, but each one can start with existing data and models, which is how I've been working so far.

---

## Prof. Lehmann

### What is novel about the project?

*To do*

### What will the clinician see or do differently?

*To do* (see also Prof. Motallebzadeh's question on what will change for the clinician)

### Have you spoken to parents and/or clinicians about the project?

*To do*

### Is the pilot project in newborns within the scope of this project?

*To do*

### How will parameter interactions be handled? What will be done if 2 parameter combinations give the same results?

*To do*

### How will transfer learning from synthetic data to real data be done?

*To do*

### How will you know if features are missing from the finite-element model?

*To do*

### How will you make sure that the model is correct?

*To do*

### If training fails, how will you know whether it is because of a problem with the model or because you need more data?

*To do*

### What will the ground truth be for the gerbil data?

*To do* (see also Prof. Funnell's question on ground truth)

### What will be done by other students?

*To do* (see also Prof. Funnell's question on what each student will do)

### Why use a transformer? What are its advantages and disadvantages?

*To do*

### How will you check for and deal with discrepancies between the model and the measured data?

*To do*

---

## Prof. Rahimi

### What literature review was done? Did it include methods and limitations of hearing screening?

*To do*

### What is original in this project?

*To do*

### What is the justification for using a transformer and not a simpler architecture?

*To do*

### What other methods have been used for this problem?

*To do*

### How will you make sure that the synthetic data represent the real data well?

*To do*

### How will you deal with uncertainty in the experimental data?

*To do*

### How was the hyperparameter optimization done?

*To do*

---

## Prof. Cooperstock

### What kinds of factors might explain differences between model and real data?

*To do*
