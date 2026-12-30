# Tooth in polarized light

An interactive simulation of human tooth ground sections between crossed polarizers. One HTML file, WebGL2, no build step.

- **Specimens:** lower molar and upper incisor in longitudinal section, crown in transverse section
- **Light:** crossed polarizers, 551 nm tint plate, reflected light with a polarizer pair, bright field
- **Controls:** stage rotation, polarizer angle, section thickness (30 to 450 µm), pan and zoom, structure labels, tap to identify tissue

## How it works

1. Tissue outlines are splines in millimetres. Laplace fields between them give the direction of enamel rods and dentinal tubules.
2. A first shader pass writes optic axis, birefringence and absorbance for every pixel.
3. A second pass follows the polarization state at 16 wavelengths (400 to 700 nm) and converts the result to colour.

## Limits

Everything is drawn by code; there are no photographs in it. Outlines are generic, and local Δn values and microstructure were tuned by eye. Do not cite them as measurements.

## Visual references

The look of the enamel and tubules was checked by eye against polarized-light ground sections in the Poja Histology Collection (L. G. Poels and P. H. K. Jap, via the University of Utah HEAL library), for example [enamel](https://collections.lib.utah.edu/ark:/87278/s6ff6vmq) and [dentinal tubules](https://collections.lib.utah.edu/ark:/87278/s6rv3qxw).
