# Data Export V2 API

## POST /segments/v1/exports

### Request fields

#### segement_id (string)

The segment id of the segment created in FullStory. See [finding a segment created in FullStory](https://github.com/patrick-fs/segment-export-cli#finding-a-segment-id-in-fullstory).

#### type (string)

Allowed values are `TYPE_EVENT` and `TYPE_INDIVIDUAL`

#### format (string)

Allowed values are `FORMAT_NDJSON` and `FORMAT_CSV`

#### time_range (object)

The `time_range` object has two fields: `start` and `end`:

```
time_range: {
  start: string,
  end: string
}
```