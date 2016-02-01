Staging instance at https://hidden-journey-48356.herokuapp.com

|Resources|Fields|
|------|-------|
|`missions`|`title` `description` `start_time`|
|`people`|`name` `title` `photo_url`|
|`audio_chunks`|`title` `url` `met_start` `met_end`|
|`channels`|`title` `description`|
|`transcript_items`|`text` `met_start` `met_end`|
|`stories`|`title` `description`|
|`moments`|`title` `description` `met_start` `met_end`|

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

