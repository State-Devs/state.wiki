# API Detailer

All 🔒 identified requests should require server-secure header authentication. All others can make for a public/keyed API if desired.

## Groupage System Endpoints

### Claims Detailer

Claims should always be represented as a string in API transactions, string format is as follows:

Chunk info: `chunkX,chunkY`

Settings overrides follow in the format `yyny` and for all `y` will `NOT` that setting. The settings order is `pvp, public, interact, containers` **(TBD)**.

The owner is optionally represented by their UUID, if there is none, omit it.

Final format: `{chunk};{overrides};{owner?}`

### Group Basics


- **CREATE** `/api/v1/groups` - *POST* 🔒
  
  Request:
  ```json5
    {
        "name": "<limited length>",
        "emblem": "<3-5 char>",
        "description": "<str>",
        "owner": "<player UUID>"
    }
  ```

  Response:
  ```json5
    {
        "code": 200,
        "group": "<group UUID/'null'>"
    }
  ```
- **READ** `/api/v1/groups/<UUID|emblem>?claims=true` - *GET*
  
  If query `claims` is set to false, exclude the `claims` array in `settings`.

  Response:
  ```json5
    {
        "name": "<str>",
        "description": "<str>",
        "emblem": "<str>",
        "group": "<group UUID>",
        "settings": {
            "pvp": true,
            "public": true,
            "interact": false,
            "containers": false,
            "claims": ["-3,-8;ynyn;<player UUID>"]
        },
        "members": [
            "<player UUID>#<permission>",
            ...
        ]
    }
  ```

- **READ** `/api/v1/groups/list` - *GET*

  Response:
  ```json5
    {
        "groups": [
            "<group UUID>",
            "<group UUID>",
            ...
        ]
    }
  ```

- **DELETE** `/api/v1/groups/<UUID>/disband` - *POST* 🔒

  **NOTE**: This endpoint should only archive the group instead of deleting it incase it was incorrectly removed.

  Request:
  ```json5
    {
        "reason": "<str>", // for logging
        "user": "<player UUID>" // for logging
    }
  ```

  Response:
  ```json5
    {
        "code": 200,
        "name": "<str>"
    }
  ```

- **UPDATE** `/api/v1/groups/<UUID>/settings` - *POST* 🔒

  Request:
  ```json5
    {
        "name": "<str>",
        "description": "<str>",
        "emblem": "<str>",
        // "setting name": new value
        "settings": {
            "pvp": true,
            "public": true,
            "interact": false,
            "containers": false
        }
    }
  ```

  Response:
  ```json5
    {
        "code": 200,
        "name": true,
        "description": false,
        "emblem": true,
        // "setting name": was changed?
        "settings": {
            "pvp": true,
            "public": true,
            "interact": false,
            "containers": false
        }
    }
  ```

---

### Group Members

- **UPDATE** `/api/v1/groups/<UUID>/members` - *POST* 🔒
  
  Request:
  ```json5
    {
        "action": "<add/remove/promote>", // promote serves as demote.
        "player": "<player UUID>",
        "permission": "0->255" // if "remove", ignore this parameter.
    }
  ```

  Response:
  ```json5
    {
        "code": 200,
        "disbanded": false // true if 0 members left.
    }
  ```

- **READ** `/api/v1/groups/<UUID>/members` - *GET*
  
  Response:
  ```json5
    [
        "<player UUID>#<permission>",
        "<player UUID>#<permission>"
        ...
    ]
  ```

