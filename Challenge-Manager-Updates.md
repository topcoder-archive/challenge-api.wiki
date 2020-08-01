1. `GET /challenge-tracks?isActive=true`
2. `GET /challenge-types?isActive=true`

Create a challenge now looks like this:
```json
{
  "typeId": "uuid",
  "trackId": "uuid",
  "status": "New",
  "timelineTemplateId": "",
  "phases": [],
}
```