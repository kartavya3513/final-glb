# Aligning replacement wheels

Open [the configurator](index.html) through a local server. From the project directory run `python -m http.server 8000 --bind 127.0.0.1` and visit http://127.0.0.1:8000/. The browser loads Three.js from jsDelivr.

## Import order matters

1. Load the core chair without the replaceable wheels. Wait for the chair to appear.
2. Import a complete wheel assembly into A, then another into B. The viewer calculates each base position when the assembly loads. Reimport both after changing the core.
3. Click **Show Option A**. Adjust scale first, then move Y to meet the chair column. Use X and Z to centre the joint. Orbit underneath to check the fit.
4. Click **Show Option B** and repeat. Use the Show buttons to compare the two at the same camera angle. The scale panel’s Edit buttons alone can select a hidden assembly.

## Values restored by Reset

| Option | X | Y | Z | Scale |
| --- | ---: | ---: | ---: | ---: |
| A | -0.360 | -0.273 | 0.525 | 2.072 |
| B | -0.308 | -0.247 | 0.421 | 1.968 |

Position values are offsets from the calculated base. Scale runs from 1 to 3. If the smallest setting is too large, reduce the assembly size in the source file and export again.

**Reset View** moves the camera. Each wheel panel resets only its own values for the selected option. Record custom values before reloading the page. The defaults live in `defaults` and `defaultScale` in [index.html](index.html).
