# speedlines-mirror

The GitHub backup for the speedlines flight displays.

`https://beepboophomelab.github.io/speedlines-mirror/` is the firmware's **second baked-in address**. A display
fetches `manifest.json` from here only after about 30 days of failures at its home address (flights.speedlines.uk).

- **Signed public files only**: a manifest and list with their signatures, and firmware files whose SHA-256s are in
  the signed manifest. The publisher in the flight-display repo writes them; don't edit them by hand. Never secrets
  or private keys.
- **Never a custom domain** (no CNAME file, nothing under Settings > Pages): this copy has to work without
  speedlines.uk.
- **Never rename this repository or the beepboophomelab account**: the address is compiled into firmware already in
  people's homes, and a GitHub Pages address doesn't follow a rename.
