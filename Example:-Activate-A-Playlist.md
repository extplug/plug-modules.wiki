Code
----

```javascript
function activatePlaylist(playlistId) {
    var target = plugPlaylists.findWhere({
        id: playlistId
    });
    plugPlaylists.setVisible(target);
    PlugEvents.dispatch(new PlaylistActionEvent(PlaylistActionEvent.ACTIVATE));
    PlugEvents.dispatch(new PlaylistActionEvent(PlaylistActionEvent.LOAD));
}