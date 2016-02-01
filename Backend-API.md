List and show are public on all resources except audio_segments. Modifications require API token.

## Resources

|Resource|Fields|Associations|
|------|-------|-------|
|`missions`|`title` `description` `start_time`||
|`people`|`name` `title` `photo_url`||
|`audio_segments`|`title` `url` `met_start` `met_end`|`channel_id`|
|`channels`|`title` `description`|`transcript_part_ids` `audio_segment_ids`|
|`transcript_items`|`text` `met_start` `met_end`|`person_id` `channel_id`|
|`stories`|`title` `description`|`moment_ids`|
|`moments`|`title` `description` `met_start` `met_end`|`channel_ids` `story_ids`|




## Staging instance
https://hidden-journey-48356.herokuapp.com
token: exploreapollo

## Examples

#### List Stories
`https://hidden-journey-48356.herokuapp.com/api/moments`

#### Create Story
```bash
curl -X POST -H "Content-Type: application/json" -H "Authorization: Token token=exploreapollo" -d \
'{"title":"test story","description":"The story", "moment_ids": [1, "alarm-solving"]}' \
https://hidden-journey-48356.herokuapp.com/api/stories
```

#### Update Story
```bash
curl -X PATCH -H "Content-Type: application/json" -H "Authorization: Token token=exploreapollo" -d \
'{"title":"Updated story","description":"The story", "moment_ids": ["alarm-solving"]}' \
https://hidden-journey-48356.herokuapp.com/api/stories/{story_id}
```

