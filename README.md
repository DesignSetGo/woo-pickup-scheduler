<!-- AUTO-GENERATED from packages/astro/src/packs/woo/components/PickupScheduler. Edit there, then run: npm --prefix packages/astro run gen -->

# Local Pickup Scheduler

Calendar widget for storefront orders fulfilled in person. Customer picks a slot; admin gets a booking.

## Manifest

```json
{
  "manifest_version": 1,
  "id": "woo-pickup-scheduler",
  "name": "Local Pickup Scheduler",
  "description": "Calendar widget for storefront orders fulfilled in person. Customer picks a slot; admin gets a booking.",
  "version": "0.1.0",
  "entry": "index.html",
  "isolation": "iframe",
  "display": {
    "modes": [
      "block",
      "page"
    ],
    "default": "block"
  },
  "permissions": {
    "read": [
      "email"
    ],
    "write": []
  },
  "email": {
    "recipients": [
      "admin"
    ]
  },
  "runtime": {
    "sandbox": "strict",
    "external_origins": []
  },
  "bundleDefaults": {}
}
```

## Install

Upload this bundle as a zip via `wp-admin → DesignSetGo Apps → Add app`, or deploy with the CLI:

```bash
designsetgo apps deploy --path examples/woo-pickup-scheduler/
```

## Source

Generated from `packages/astro/src/packs/<pack>/components/<Component>/`. To edit, change the source and re-run `npm --prefix packages/astro run gen`.
