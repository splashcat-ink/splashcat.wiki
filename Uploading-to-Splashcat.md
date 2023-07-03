# Uploading to Splashcat

Splashcat's ingest endpoint is at `https://splashcat.ink/battles/api/upload/`. It takes in a JSON object.

Valid content types are `application/json` and `application/x-msgpack`/`application/x-messagepack`. In the case of the latter, the request body must be encoded using MessagePack. 

Requests must be authenticated using an API Key. This key can be obtained by logging in to Splashcat and going to the [settings page](https://splashcat.ink/users/settings/).
API Keys are sent on HTTP headers as `Authorization: Bearer <API Key>`. 

The request body can contain the following parameters. 

```json5
{
  "battle": {}, // required, see more below
  "data_type": "splashcat", // required, must be `splashcat`
  "uploader_agent": {
    "name": "", // max of 32 characters
    "version": "", // max of 50 characters
    "extra": "" // max of 100 characters. displayed as a string at the bottom of battle details. useful for debug info such as manual/monitoring modes
  }
}
```

The `battle` key contains the battle's details. This is easiest seen here https://json-schema.app/view/%23?url=https%3A%2F%2Fsplashcat.ink%2Fbattles%2Fapi%2Fschemas%2Fsplashcat.schema.json

The raw JSON schema is at https://splashcat.ink/battles/api/schemas/splashcat.schema.json

## Listing uploaded battles

The endpoint `https://splashcat.ink/battles/api/recent/` requires the same authorization header as above. It returns a JSON object containing the SplatNet 3 battle ids submitted above.
This should be use to prevent sending of duplicate data. 

### Example Response
```json5
{
  "battle_ids": [
    "u-aqakx57moksseibsznmm_20230612T194428Z",
    "u-aqakx57moksseibsznmm_20230612T194153Z",
    "..."
  ]
}
```