Code
----

Changes the current active playlist to the one by the given ID, and reloads it.

```javascript
var Events = plugModules.require('plug/core/Events')
var PlaylistActionEvents = plugModules.require('plug/events/PlaylistActionEvent')
var playlists = plugModules.require('plug/collections/playlists')
function activatePlaylist(pid) {
    var target = playlists.findWhere({ id: pid });
    // The ACTIVATE event activates the current selected playlist, so we select it first
    playlists.setVisible(target);
    Events.dispatch(new PlaylistActionEvent(PlaylistActionEvent.ACTIVATE));
    // activating a playlist doesn't automatically load it, so it shows up as an empty
    // playlist initially.
    Events.dispatch(new PlaylistActionEvent(PlaylistActionEvent.LOAD));
}
```

Usage
-----

```javascript
activatePlaylist(playlistId)
```