# UMI (Unified Map Interface)

A Telegram bot built with n8n that turns a typed Philippine address or a shared location pin into a map image, coordinates, one-tap navigation links, and a list of nearby landmarks. It also supports route mode: type "from A to B" and get a route map with driving distance and estimated travel time.

Personal project, built for a freelance real estate agent who was spending a lot of time looking up locations, taking screenshots, building navigation links, and checking what is around each property. UMI does it in one message.

## Features

- **Single place mode:** type an address or landmark and get a map image with a pin, full address, coordinates, a Google Maps link, and Google Maps and Waze navigation links.
- **Location pin input:** share a Telegram location pin (paperclip, Location). UMI skips geocoding, finds the address by reverse geocoding, and returns the same output as single place mode. Meant for site visits.
- **Nearby landmarks:** after the map of a single place or pin, a second message lists landmarks within 1.5 km, grouped by type (schools, health, markets, churches, banks, transport), with distance and a Google Maps link for each. Not included in route mode.
- **Route mode:** type `from [start] to [destination]` (also accepts "papuntang", "papunta sa", "hanggang") and get a map with the route line, start and end markers, driving distance (km), and estimated time (minutes, no traffic).
- **Multi-step geocoding:** if the first lookup fails, the bot retries with expanded abbreviations (Ave, Blvd, Rd, Brgy), then falls back to Geoapify. Vague matches (city-level only, or low confidence) are rejected, so the bot never returns a wrong pin for an address it cannot find.
- **Readable maps:** OpenStreetMap Carto style, zoom 16 for single places and pins, 2x pixel density in JPEG.
- **Error handling:** friendly "add more detail" reply when a place is not found. If the map image cannot be fetched, the bot still sends the address, coordinates, and links, plus a warning line with the reason (API key masked).
- **Access restriction:** only an authorized Telegram user ID can use the bot.
- **Philippines focus:** text geocoding is limited to country code `PH`.

## How it works

```
Telegram Trigger
  -> If (authorized user?)
  -> HTTP Request (Nominatim)
  -> Code in JavaScript (geocode / pin, route, map URL, map check, nearby, text)
  -> If1 (found = true?)
       true  -> Send a photo message (map + caption)
       false -> Send a text message (help, errors, nearby list, text-only fallback)
```

For a single place or pin, the Code node returns up to two items: the map (sent as a photo) and the nearby landmarks text (sent as a message). n8n does not guarantee the order of the two messages, but the map normally arrives first.

The Code node handles most of the logic:

1. Reads the chat ID, message text, and location (if any) from the trigger.
2. Handles `/start`.
3. Detects route mode with a regular expression (skipped for location pins).
4. Geocodes with fallbacks: Nominatim, Nominatim with expanded abbreviations, then Geoapify. Rejects vague results (city, state, county, country, postcode, district) or confidence below 0.6.
5. For location pins, uses the coordinates directly and reverse geocodes the address with Geoapify.
6. Waits 1.1 seconds between Nominatim calls to respect its rate limit.
7. Gets the driving route, distance, and duration from OSRM, and samples the route to about 60 points to keep the map URL short.
8. Builds the Geoapify static map URL and checks that the image loads before replying.
9. Gets nearby landmarks from the Geoapify Places API, keeps named places, groups them, sorts by distance, and shows the 3 closest per group.
10. Formats the reply text and returns the items.

> **Note about the Code node:** the exported `Mapping_UMI.json` in this repo contains a placeholder in the Code node (`YOUR_GEOAPIFY_API_KEY` and a TODO), not the full script. Paste the full script into the Code node after importing, and set your own API key there.

## Usage

| Input | Example |
|---|---|
| Single place | `[Place Name], [City], [Province]` |
| Location pin | Paperclip, Location, then send a location |
| Route | `from [Place A], [City], [Province] to [Place B], [City], [Province]` |
| Help | `/start` |

Tips: include barangay, city, and province for better results. Abbreviations like Ave and Brgy are handled, but some roads and places are missing or named differently in OpenStreetMap. If a street is not found, try a different spelling or a nearby landmark.

## Setup

### Requirements

- n8n (n8n Cloud recommended, since the Telegram Trigger needs a public HTTPS URL)
- A Telegram bot created with [@BotFather](https://t.me/BotFather)
- A [Geoapify](https://myprojects.geoapify.com) API key (free tier is enough to start)

### Steps

1. **Import** `Mapping_UMI.json` into n8n (Workflows, Import from file).
2. **Telegram credential:** create a Telegram API credential with your bot token and assign it to the Telegram Trigger and the two Telegram send nodes.
3. **Authorized user:** in the first **If** node, replace `0` with your Telegram user ID. You can find it in the Telegram Trigger output at `message.from.id`. Messages from anyone else are ignored.
4. **Geoapify key:** set your key in the `GEOAPIFY_KEY` constant at the top of the Code node. In the key settings, do not restrict by domain, referrer, or IP, because Telegram's servers download the map image.
5. **HTTP Request (Nominatim):** open the node, go to Settings, and set **On Error** to **Continue**. Location pins have no text, so without this the flow stops before the Code node.
6. **Publish** the workflow. Changes in the editor affect the live bot only after publishing.

## Settings

### Map (Geoapify Static Maps)

| Setting | Single place / pin | Route |
|---|---|---|
| style | osm-carto | osm-carto |
| size | 600 x 450 | 600 x 450 |
| scaleFactor | 2 (final image 1200 x 900) | 2 (final image 1200 x 900) |
| format | jpeg | jpeg |
| zoom | 16 | automatic (fits the route) |
| markers | red pin | green start, red destination |

If a map fails to load, lower the size (for example 500 x 375) or the zoom. For a closer view use zoom 17, for a wider view 15.

### Nearby landmarks (Geoapify Places)

| Group | Geoapify categories |
|---|---|
| Edukasyon (schools) | `education.school`, `education.college`, `education.university` |
| Kalusugan (health) | `healthcare.hospital`, `healthcare.clinic_or_praxis`, `healthcare.pharmacy` |
| Pamilihan (markets) | `commercial.supermarket`, `commercial.marketplace`, `commercial.shopping_mall` |
| Simbahan (churches) | `religion.place_of_worship` |
| Bangko (banks) | `service.financial.bank` |
| Transportasyon (transport) | `public_transport` |

The search radius is the `RADIUS` constant in the Code node (currently 1500 m). The number of results per group is the `.slice(0, 3)` in the code.

## External services

| Service | Used for | Notes |
|---|---|---|
| Telegram Bot API | Receive and send messages, photos, and location pins | Bot token is set in n8n, not in the workflow file |
| Nominatim (OpenStreetMap) | Primary geocoding | Free, needs a User-Agent header, about 1 request per second |
| Geoapify Geocoding API | Fallback geocoding and reverse geocoding for pins | Same API key |
| Geoapify Places API | Nearby landmarks | Same API key |
| OSRM (router.project-osrm.org) | Driving route, distance, duration | Public demo server, no traffic data |
| Geoapify Static Maps API | Map image with markers and route line | Each map is requested twice (map check and Telegram) |
| Google Maps and Waze | Navigation | Deep links only, not API calls |

## Security notes

- Never commit your Geoapify key, Telegram bot token, or Telegram user ID. This repo uses placeholders (`YOUR_GEOAPIFY_API_KEY`, and `0` for the user ID).
- A safer setup than a constant in the Code node is to store the key in an n8n credential or environment variable and read it from there.
- If a key is ever shown in a screenshot, chat, or exported file, regenerate it in the Geoapify dashboard and delete the old one.
- Location pins are real coordinates of a property or the agent's position. They are sent to Geoapify (reverse geocoding, places, maps) and are not stored by the workflow.
- Access is restricted by Telegram user ID, so only the authorized user gets replies.

## Limitations

- Searches addresses, places, and pins only. It does not show lot or parcel boundaries.
- Some roads, buildings, and local names are missing or spelled differently in OpenStreetMap, so not every address can be found. Nearby landmarks without a name are skipped.
- Maps are OpenStreetMap-based, so satellite imagery is not available.
- Estimated travel time has no live traffic.
- Nominatim and the OSRM demo server are public services with usage limits. Heavy use may need a self-hosted or paid alternative.
- One search uses several Geoapify calls (map check, map in Telegram, nearby places, plus reverse geocoding for pins). The map check can be removed once the setup is stable to save credits.
- The HTTP Request (Nominatim) node is not used by the Code node and could be removed to simplify the flow.

## Possible improvements

- Show nearby landmarks as numbered markers on the map
- Configurable radius or category choice (for example, buttons)
- Save searched locations to Google Sheets
- Support multiple authorized users
- Lot or parcel overlay
