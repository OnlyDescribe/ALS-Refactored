# KeyGame fork

- Upstream: https://github.com/Sixze/ALS-Refactored (`upstream/main`).
- Fork: https://github.com/OnlyDescribe/ALS-Refactored (`origin`).
- `main` mirrors upstream. `ue5.8-adapt` carries the project patch on the
  UE 5.8 upstream baseline `b754d6f0` (2026-09-27 refresh).

The only behavioral patch removes `Config/Input.ini`. The host project owns
its input classes and debug bindings; installing ALS must not override them.
Engine-version, replication-macro and RigVM adaptations now come from upstream.
Keep new project behavior in host subclasses/configuration where possible.

Update by fetching upstream, reviewing its changes and replaying this small
patch on the new baseline. Keep a backup ref before rewriting published
adaptation history. Publish only to the fork, then update the host gitlink.
Use an explicit `--force-with-lease` only when an existing adaptation branch
must be rewritten; never force-push upstream or the upstream-mirror `main`.

Validation uses the host's normal UE 5.8 KeyEditor build, followed by the
relevant locomotion/camera/network runtime checks. A clean Git merge alone
does not validate animation assets or multiplayer behavior.
