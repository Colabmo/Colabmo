# [FPD.DEV](https://www.fpd.dev/?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=readme_home) · Display engineering at Colabmo

We design custom LCD modules and the electronics that drive them. Our work ranges from making a display readable in direct sunlight to controlling its backlight for use with night vision goggles.

## Display interfaces and backlights

**[MIPI DSI to LVDS adapter · PCA-003220-00](https://github.com/Colabmo/mipi-dsi-to-lvds)**

Connecting a MIPI DSI host to an LVDS panel? Start with the host pinout and the panel’s input timing. The guide includes a worked timing example, a [fillable host and panel worksheet](https://github.com/Colabmo/mipi-dsi-to-lvds/blob/main/PCA-003220-00-Host-Panel-Worksheet-A-P01.pdf?raw=true) and four ways to control daylight and NVIS brightness.

[View the board in 3D](https://mipi-dsi-lvds-touch-pwm.fpd.dev/) · [Read the integration guide](https://www.fpd.dev/mipi-dsi-to-lvds-adapter?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=readme_integration_guide) · [Get the datasheet](https://www.fpd.dev/pca-003220-00?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=readme_documents#documents)

**[Four-channel DAY/NVIS LED backlight driver · PCA-003223-00](https://github.com/Colabmo/programmable-led-backlight-driver)**

Compare I²C and external PWM control. A 500 Hz example shows how pulse width and current affect the average LED current in each mode. [Explore the driver design](https://www.fpd.dev/day-nvis-programmable-i2c-4-channel-led-driver-for-lcd-display?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=readme_driver).

## Cable design, display testing and optics

| Guide | Try it on FPD.DEV |
| --- | --- |
| [ConnectorCanvas™](https://github.com/Colabmo/lcd-cable-designer) · Change six wire lengths and check that every pin assignment stays intact. | [Open the cable designer](https://connectorcanvas.fpd.dev/) |
| [Pixel Perfect™](https://github.com/Colabmo/display-test-pattern-generator) · Center a 960 × 960 test window in a 1920 × 1080 raster and check for scaling. | [Generate test patterns](https://www.fpd.dev/display-test-pattern-generator?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=readme_generator) |
| [OpticalOracle™](https://github.com/Colabmo/lcd-sunlight-readability) · Compare reflections from four optical stacks at 10,000 lux with display brightness fixed at 500 cd/m². | [Run the sunlight readability simulator](https://www.fpd.dev/opticaloracle?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=readme_simulator) |

## Display engineering resources

- Compare optical bonding and backlight options for [sunlight-readable LCDs](https://www.fpd.dev/sunlight-readable-displays?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=readme_sunlight).
- Explore the tradeoffs between daylight brightness and low-light performance in [dual-mode NVIS displays](https://www.fpd.dev/nvis-daylight-displays?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=readme_day_night).
- See how a heater, EMI shielding and NVIS filtering fit into one module in our [3ATI square LCD case study](https://www.fpd.dev/3ati-3-4-inch-square-lcd?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=readme_3ati_case_study).

[Discuss a display project with FPD.DEV](https://www.fpd.dev/contactus?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=readme_contact)

