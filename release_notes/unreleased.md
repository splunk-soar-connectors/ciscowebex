**Unreleased**
* Display Webex recording details and AI meeting summaries in native SOAR tables, including when the recording name is missing; retain available output fields and download URLs.
* Handle Webex email and role arrays in user actions and return Webex user status in get user results.
* Preserve existing OAuth authorization when upgrading an SDK asset.
* Apply the asset's server certificate verification setting consistently to OAuth token exchange, refresh, and API requests.
* Show the SDK OAuth callback URI during Test Connectivity and document redirect URI registration for new and upgraded assets.
* Validate message, user, and participant limits as positive integers; reject zero or fractional values before API requests.
* Keep completed recording details available if a later recording request fails.
* Return room results with Room Name and ID fields.
* Add a make request action for Webex API paths using the asset's personal-token or OAuth authentication; return HTTP status and response text.
