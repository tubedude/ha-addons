# Changelog

## 7.2.4

- Update Tailscale to 1.106.5

## 7.2.3

- Update mosquitto to 2.1.4. This includes the 2.1.3 security fixes, see
  [Mosquitto changelog](https://mosquitto.org/ChangeLog.txt)
- Update Tailscale to 1.106.4

## 7.2.2

- Update Tailscale to 1.102.4

## 7.2.1

- Fix 7.2.0 failing to start. Removing `auth_opt_http_superuser_uri` and
  `auth_opt_http_aclcheck_uri` looked like the natural companion to registering
  the HTTP backend for `user` only, but go-auth validates that every URI is
  present when it constructs the backend, before `register` narrows what the
  backend is asked:

  ```
  fatal  Backend register error: couldn't initialize http backend with error
         HTTP backend error: missing remote options:  http_aclcheck_uri.
  ```

  Both are declared again and neither is consulted — with `register user` the
  plugin logs `Acl check with backend Files` and asks no superuser question.

## 7.2.0

- Per-user ACLs that actually apply. Add an optional `acl` list to any entry in
  `logins`, holding mosquitto ACL lines without the leading `topic` keyword:

  ```yaml
  logins:
    - username: bobby_car
      password: ...
      acl:
        - readwrite bobby/geely/#
        - write homeassistant/+/bobby_geely/+/config
  ```

  A user with no `acl` list keeps unrestricted access, so configurations written
  before this release are unaffected.

- The HTTP backend is now registered for authentication only
  (`auth_opt_http_register user`), and `auth_opt_http_superuser_uri` /
  `auth_opt_http_aclcheck_uri` are gone. **This is what makes the above work.**
  The Supervisor answers the superuser question affirmatively for every user it
  authenticates, including local ones from `logins`; a go-auth superuser skips
  ACL checks entirely; and a native `acl_file` cannot help, because under
  mosquitto's plugin semantics a file ACL can only widen access, never deny. The
  upshot was that per-user ACLs silently did nothing — including the `customize`
  plus `acl_file` recipe still documented upstream in DOCS.md.

- **Breaking:** clients logging in with Home Assistant *account* credentials are
  authenticated by the HTTP backend but have no entry in the ACL file, so they
  now have no topic access. Give them an entry under `logins` instead. The
  internal `homeassistant` and `addons` users are written out with
  `topic readwrite #` and are unaffected.

## 7.1.0

- Add `log_dest` and `log_type` configuration options

## 7.0.1

- Fix regression where clients with `/` in their client id (e.g. `govee2mqtt`) were rejected with "ACL denying access to client with dangerous client id" after the mosquitto 2.1 upgrade ([#4564](https://github.com/home-assistant/addons/issues/4564))

## 7.0.0

- Remove unsupported architectures (armhf, armv7, i386)
- Update base image to Debian 13 (trixie)
- Update mosquitto to 2.1.2, see [Mosquitto changelog](https://mosquitto.org/ChangeLog.txt) for the list of changes
- Update libwebsockets to 4.5.8
- Update mosquitto-go-auth to 3.0.0
- Fix Home Assistant mqtt service (de)registration in init scripts

## 6.5.2

- Update mosquitto to version 2.0.22

## 6.5.1

- Update mosquitto to version 2.0.21

## 6.5.0

- Update base image to Debian 12 (bookworm)
- Update mosquitto to version 2.0.20
- Update mosquitto-go-auth to version 2.1.0
- Update libwebsockets to version 4.3.3

## 6.4.1

- Increase default max_queued_messages to 8192 to fix dropped messages during Home Assistant startup

## 6.4.0

- Update mosquitto to 2.0.18

## 6.3.1

- Add ability to use a pre-hashed password for custom logins

## 6.3.0

- Update mosquitto to 2.0.17

## 6.2.1

- Add explicit dependencies for dynamic security plugin and asynchronous name resolver

## 6.2.0

- Update mosquitto to 2.0.15
- Update libwebsockets to 4.3.2 (fixes Unable to create websockets listener)

## 6.1.3

- Change timestamp format in logs

## 6.1.2

- Add debug option to help with issues

## 6.1.1

- Don't purge openssl in cleanup

## 6.1.0

- Update mosquitto to 2.0.11
- Remove `mosquitto-auth-plug` and replace with `mosquitto-go-auth` 1.8.2
- Change base image from Alpine to Debian (required for `mosquitto-go-auth`)

Note: Mosquitto 2.0.0 did contain some breaking changes. We don't anticipate
most users to be affected by them but if you have a heavily customized mosquitto
config we would advise reviewing [their changelog](https://mosquitto.org/ChangeLog.txt).

## 6.0.2

- Mention homeassistant and addon users in ACL doc

## 6.0.1

- Fix loading custom mosquitto configuration

## 6.0.0

- Support for anonymous logins has been removed
- Replaced Home Assistant authentication handling
- Merged local account handling with authentication plugin
- Add watchdog endpoint for health monitoring
- Updated mosquitto to 1.6.12
- Updated mosquitto auth plugin to 0.1.5
- Migrate add-on layout to S6 Overlay
- Migrate all script to use Bashio
- Update base image to Alpine Linux 3.13
- Add port descriptions

## 5.1.1

- Update options schema for passwords

## 5.1.0

- Add cafile option in configuration
- Add require_certificate option in configuration

## 5.0.0

- Update mosquitto 1.6.3 / Alpine 3.10
- Migrate to `mosquitto-auth-plug` from pvizeli
- Use auth cache for faster reauthentication

## 4.3.0

- Fix password generator with new images

## 4.2.0

- Enable quiet logging for http auth plugin

## 4.1.0

- Update mosquitto 1.5.6

## 4.0.0

- Use Alpine 3.7 because libwebsocket 3.0.0 is broken on Alpine 3.8
