Selenium IDE sends events throughout it's use to notify plugins of playback status or recording status.  
An event [[request | Sending and Receiving Requests]] is very similar to an action request.  
### Event Request
```js
{
  action: "event",
  event: "recordingStarted",
  options: {
    event specific keys...
  }
}
```
- `action` - `event`, indicates that the action to be taken is an event.
- `event` - a unique identifier for that event.
- `options` - a JavaScript object containing information about that event.

### Responding to Events
Some events are notification only, meaning Selenium IDE will not let you have a chance to stop it to do you computation, while on some Selenium IDE can wait, refer to the [[List of Events | Selenium IDE Playback Events#list-of-events]] for reference.  
Responding to events is just as any request, have a look at [[Receiving Requests | Sending and Receiving Requests#receiving-requests]].

## List of Events