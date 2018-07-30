Due to the discrepancy between the description of the [MU V2 API](https://github.com/orvice/ss-panel/wiki/Mu-V2) and the actual API we use, it should be good if the actual API Reference is stated clearly here so if you want to write your own web panel, you will be able to write one compatible with `shadowsocks-py-mu`.

Part of the contents of this wiki page is from [MU V2 API](https://github.com/orvice/ss-panel/wiki/Mu-V2).

## Main Difference

1. In the Wiki of [MU V2 API](https://github.com/orvice/ss-panel/wiki/Mu-V2), it states that it use `Token` in the HTTP header to authenticate. However, `shadowsocks-py-mu` uses `key=<MuKey>` in the GET parameters. Indeed this is supported by `ss-panel` (at the time this wiki is written), even though it is not mentioned in its wiki.
2. `node` GET parameter will be appended in the query of user list. **This is not supported by ss-panel**.

## API Reference

> `<*>` represents the value of the item of the configuration. For example, `<API_URL>` represents the value of `API_URL` in the config file.

### Common parameters

> These parameters will be appended in all requests

| Key |   Value    |   Type   |
|-----|------------|----------|
| key | <API_PASS> | HTTP GET |

### GET <API_URL>/user

> This method pulls user list from the server, and check, for those with `enable`!=0 && `switch`!=0 && `u`+`d`<`transfer_enable`, whether they are in the existing server list. If yes then skip. If no then start a new server.

Request Parameters:

| Key  |     Value     |   Type   |
|------|---------------|----------|
| node | <API_NODE_ID> | HTTP GET |

Example Request:

```
curl -X GET "http://example.com/mu/v2/?key=abcdef&node=1"
```

Response (JSON) Format:

| Key  | Value Type |      Description      |
|------|------------|-----------------------|
| data | JSON List  | Contains user objects |

Each user object must contain the following keys:

|       Key       |                  Value Type                   |              Description               |
|-----------------|-----------------------------------------------|----------------------------------------|
| u               | integer                                       | total upload traffic                   |
| d               | integer                                       | total download traffic                 |
| port            | integer (unique)                              | port to listen for this server         |
| transfer_enable | integer                                       | allowed maximum sum of upload+download |
| passwd          | text                                          |                                        |
| switch          | integer                                       | must not be 0 for the server to start  |
| enable          | integer must not be 0 for the server to start |                                        |
| email           | text                                          |                                        |
| id              | integer (unique)                              | used when uploading traffic statistics |

Example Response:

```
{
    "msg": "ok",
    "data": [
        {
            "id": 1,
            "passwd": "123gxopp",
            "t": 1463581379,
            "u": 2048,
            "d": 2048,
            "transfer_enable": 23166189568,
            "port": 21567,
            "switch": 1,
            "enable": 1,
            "method": "rc4-md5"
        },
        {
            "id": 1,
            "passwd": "123gxopp",
            "t": 1463581379,
            "u": 2048,
            "d": 2048,
            "transfer_enable": 23166189568,
            "port": 21567,
            "switch": 1,
            "enable": 1,
            "method": "rc4-md5"
        }
    ]
}
```

### POST /users/{id}/traffic

> This is used to report user data usage to the web panel. `id` is the one obtained in the user pull above.

Request Parameters:

|   Key   |                     Value                     |   Type    |
|---------|-----------------------------------------------|-----------|
| d       | (the sum of upload+download from last report) | HTTP POST |
| u       | 0                                             | HTTP POST |
| node_id | <API_NODE_ID>                                 | HTTP POST |

Example Request:

```
curl -X POST -H "Cache-Control: no-cache"  -H "Content-Type: application/x-www-form-urlencoded" -d 'u=0&d=1024&node_id=1' "http://example.com/mu/v2/users/1/traffic?key=abcdef"
```

Response Format:

**None - Any reponse will be ignored, as long as the returned status code is 20X**