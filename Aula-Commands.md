# Control the slideshow of an Aula
```
{
    "command": {
        "name": "CHANGE_SLIDE",
        "channels": ["aula-54-slides"],
        "data": {
          "method": "prev"
        }
    }
}
```
# Activity Popups

In the data field, takes a list of activityTypes. activityType can be one of:

* multipleChoice
* dragAndDropToImageCollab

```
{
  "command": {
    "name": "SHOW_ACTIVITY_POPUP",
    "channels": ["aula-54"],
    "data": [
      {
        "activityType": "multipleChoice",
        "model": {
          "question": <question string,
          "answer": <index of answer>,
          "choices": [
            <choice 1>,
            <choice 2>,
            <choice N>
          ]
        }
      },
      {
        "activityType": <any other activity type>,
        "model": ...
  }
}
```