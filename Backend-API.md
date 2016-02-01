Staging instance at https://hidden-journey-48356.herokuapp.com

|Resources|
|------|
|`missions`|
|`people`|
|`audio_chunks`|
|`channels`|
|`transcript_items`|
|`stories`|
|`moments`|

## Examples

List Stories
Example call: `https://hidden-journey-48356.herokuapp.com/api/moments`

Create Story: 
```bash
curl -H "Content-Type: application/json" -X POST -d \
'{"title":"test story","description":"The story", "moment_ids": [1, "alarm-solving"]}' \
https://hidden-journey-48356.herokuapp.com/api/stories
```

Update Story: 
```bash
curl -H "Content-Type: application/json" -X PATCH -d \
'{"title":"Updated story","description":"The story", "moment_ids": ["alarm-solving"]}' \
https://hidden-journey-48356.herokuapp.com/api/stories/{story_id}
```

