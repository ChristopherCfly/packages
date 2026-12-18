# Cinefly fork of camera_avfoundation

The Cinefly app (`cinefly/cinefly_app_flutter_v2`) resolves `camera_avfoundation` from this
branch through a `dependency_overrides` git entry pinned by commit SHA (app issue #1162). The
branch is the 0.11.1 release plus two changes:

1. **The upstream rotation fix**, flutter/packages#13858 for flutter/flutter#196204, taken as
   it was at its head commit `8f2f918f`. Since 0.11.0+2 the plugin set `videoRotationAngle`
   from a table that is only right for back cameras, so the front camera showed upside down in
   landscape, and the iPhone 17 Pro front camera a quarter turn out even in portrait. The fix
   maps the angle per camera.
2. **Front camera frames are not mirrored** (`DefaultCamera.createConnection`). Upstream
   mirrors them, so recordings came out mirrored, and the app, which mirrors its own preview,
   showed an un-mirrored preview. An un-mirrored selfie preview with its capture locked to
   the screen turns twice as far as the phone, so a phone turned from landscape to upside down
   showed the picture upside down. Without the mirroring, recordings read correctly and the
   app's preview turns with the phone like a mirror. Before this fork, the app relied on a
   hand edit of the same line in the pub cache.

## Moving back to pub.dev

Change 1 can go once a `camera_avfoundation` release contains flutter/packages#13858.
Change 2 has no upstream equivalent, since the plugin has no mirroring option. Dropping the
fork therefore needs either an upstream option for front camera mirroring, or the app to stop
mirroring its preview and accept mirrored recordings.
