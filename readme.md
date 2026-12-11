
## Analytics and optional ads

Set `ga4_measurement_id` in `_config.yml` to the GA4 web stream ID for
`nvonkorff.github.io`. For basic traffic counts, start with enhanced measurement
off. The integration omits query strings from the initial page view. Configure any
applicable visitor consent before enabling the tag. After publishing, verify a
visit in GA4 Realtime, then use Reports for views, users and traffic sources.

To try ads, add `nvonkorff.github.io` as a site in AdSense and verify ownership with
the account-provided `ads.txt` at the repository root. Confirm the publisher ID
in `adsense_client` and complete site review and applicable consent setup. Keep
Auto ads off and create a manual 200 × 200 display ad unit. Set `adsense_slot`
to its numeric ID. The site requests an ad only on posts opened at desktop
widths of 1320px or wider. Clear `adsense_slot` to turn off the placement.

The integrations run on the configured HTTPS host in production. If the site
moves to a custom domain, update `site_services_host`.
