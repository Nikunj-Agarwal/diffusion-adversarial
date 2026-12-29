# Natural-looking adversarial examples using diffusion models

Course: AI3105 Hands on Deep Learning

Name: Anirudh Puri and Nikunj Agarwal

This notebook attacks a small digit classifier on 8x8 images. It compares a targeted FGSM attack with an attack that steers a diffusion model towards a wrong label while trying to keep the original digit readable. It then tests a defense that adds noise to the attacked image and cleans it with the diffusion model, with and without guidance from a classifier trained on noisy images. Settings are chosen on a development batch and tested once on a separate holdout batch. `audit_grid.png` shows the 24 images used in the blind visual audit.

The notebook has all codes and outputs.
