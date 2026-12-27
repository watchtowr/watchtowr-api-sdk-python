# ClientNoteAuthor


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | The ID of the user who wrote the note. Null when a service account wrote it. | 
**name** | **str** | The name of the author. Null when it is not known. | 

## Example

```python
from watchtowr_api_sdk.models.client_note_author import ClientNoteAuthor

# TODO update the JSON string below
json = "{}"
# create an instance of ClientNoteAuthor from a JSON string
client_note_author_instance = ClientNoteAuthor.from_json(json)
# print the JSON string representation of the object
print(ClientNoteAuthor.to_json())

# convert the object into a dict
client_note_author_dict = client_note_author_instance.to_dict()
# create an instance of ClientNoteAuthor from a dict
client_note_author_from_dict = ClientNoteAuthor.from_dict(client_note_author_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


