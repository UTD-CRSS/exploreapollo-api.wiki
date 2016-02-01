Jason set up a staging instance at https://hidden-journey-48356.herokuapp.com

Example call: https://hidden-journey-48356.herokuapp.com/api/moments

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

|Resources|
|------|
|`missions`|
|`people`|
|`audio_chunks`|
|`channels`|
|`transcript_items`|
|`stories`|
|`moments`|
