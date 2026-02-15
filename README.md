# X-Plane Scenery Gateway - OpenAPI Specification

An unofficial [OpenAPI 3.0](https://www.openapis.org/) specification for the [X-Plane Scenery Gateway API](https://gateway.x-plane.com/api).

This spec allows you to explore, test, and integrate with the Gateway API using any OpenAPI-compatible tool.

**[Browse the interactive API docs](https://lyestarzalt.github.io/X-Plane-getaway-OpenAPI/)**

## What is the X-Plane Scenery Gateway?

The [Scenery Gateway](https://gateway.x-plane.com) is the world's largest open-source airport scenery database for X-Plane flight simulator. Community artists submit airport scenery packs, which are reviewed by moderators and included in future versions of X-Plane.

## API Endpoints Covered

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/apiv1/airports` | Get all airports (41,000+) |
| `GET` | `/apiv1/airport/{airportCode}` | Get a single airport with scenery packs |
| `GET` | `/apiv1/scenery/{sceneryId}` | Download a scenery pack (base64 ZIP) |
| `PUT` | `/apiv1/scenery` | Upload a scenery pack |
| `GET` | `/apiv1/metadata` | Get metadata field definitions |
| `GET` | `/apiv1/stats` | Gateway database statistics |
| `GET` | `/apiv1/releases` | X-Plane release dates |
| `GET` | `/apiv1/release/{version}` | Scenery packs included in a release |

## Quick Start

### Import into Postman

1. Open Postman
2. Click **Import** (top left)
3. Select `openapi.json` from this repo
4. A full collection with all endpoints will be created

### Import into Bruno (Open Source)

1. Open [Bruno](https://www.usebruno.com/)
2. Click **Collection** > **Import Collection**
3. Select **OpenAPI V3 Spec**
4. Choose `openapi.json`

### View in Swagger Editor (Browser)

1. Go to [editor.swagger.io](https://editor.swagger.io)
2. Click **File** > **Import File**
3. Select `openapi.json`
4. Interactive docs with "Try it out" buttons will appear

### Use with curl

```bash
# Get all airports
curl https://gateway.x-plane.com/apiv1/airports

# Get a specific airport (e.g., Boston Logan)
curl https://gateway.x-plane.com/apiv1/airport/KBOS

# Get scenery pack by ID
curl https://gateway.x-plane.com/apiv1/scenery/1753

# Get Gateway stats
curl https://gateway.x-plane.com/apiv1/stats
```

## Schemas

The spec includes full type definitions for all response objects:

- **AirportSummary** - Airport listing with coordinates, status, and metadata
- **AirportDetail** - Full airport info including all scenery packs
- **SceneryPackSummary** - Scenery pack metadata (type, features, status, dates)
- **SceneryPackFull** - Full scenery pack with base64-encoded ZIP blob
- **GatewayStats** - Database metrics (airports, packs, artists)
- **Release** - X-Plane version release information

## Rate Limiting

There is currently no metering on the Gateway API, but please be considerate of server load:
- Cache the "Get All Airports" response instead of fetching it repeatedly
- Avoid unnecessary requests
- Excessive usage may result in being blocked

## Disclaimer

This is an **unofficial** community-maintained OpenAPI specification. It is not affiliated with or endorsed by Laminar Research or the X-Plane team. The API itself is provided by [gateway.x-plane.com](https://gateway.x-plane.com).

## Contributing

Found an issue or want to improve the spec? PRs are welcome!

- Fix field types or descriptions
- Add missing response examples
- Improve schema documentation
- Report inaccuracies

## License

This OpenAPI specification is provided as-is for community use. The X-Plane Scenery Gateway API is owned and operated by Laminar Research.
