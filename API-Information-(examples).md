* [Introduction](#Introduction)
* [Create room](#Create-room)
* [Join room](#Join-room)
* [Is active room](#Is-active-room)
* [Active room information](#Active-room-information)
* [Active rooms information](#Active-rooms-information)
* [End room](#End-room)
* [Fetch recordings](#Fetch-recordings)
* [Download recording token](#Download-recording-token)
* [Delete recording](#Delete-recording)

## Introduction
Plug-N-Meet server accept `json` **POST request**. You'll require to send 2 information in header:

```
API-KEY: <Plug-N-Meet Server API Key>
API-SECRET: <Plug-N-Meet Server API Secret>
```
You also require to send content type json
```
Content-type: application/json
```

Default end point will be your Plug-N-Meet Server URL: `https://plugnmeet.example.com/auth`

## Create room
End point: `/room/create`

```
{
  "room_id": "room01",
  "metadata": {
    "room_title": "Test room",
    "welcome_message": "Welcome to room",
    "room_features": {
      "allow_webcams": true,
      "mute_on_start": false,
      "allow_screen_share": true,
      "allow_recording": true,
      "allow_rtmp": true,
      "admin_only_webcams": false,
      "allow_view_other_webcams": true,
      "allow_view_other_users_list": true,
      "chat_features": {
        "allow_chat": true,
        "allow_file_upload": true
      }
    },
    "default_lock_settings": {
      "lock_microphone": false,
      "lock_webcam": false,
      "lock_screen_sharing": true,
      "lock_chat": false,
      "lock_chat_send_message": false,
      "lock_chat_file_share": false
    }
  }
}
```

## Join room
End point: `/room/getJoinToken`
```
{
  "room_id": "room01",
  "user_info": {
    "name": "Your name",
    "user_id": "Your-Unique-User-Id",
    "is_admin": true,
    "is_hidden": false,
    "user_metadata": {
      "profile_pic": "https://profile.pic/im.jpg",
      "lock_settings": {
        "lock_microphone": false,
        "lock_webcam": false,
        "lock_screen_sharing": true,
        "lock_chat": false,
        "lock_chat_send_message": false,
        "lock_chat_file_share": false
      }
    }
  }
}
```

## Is active room
End point: `/room/isRoomActive`
```
{
  "room_id": "room01"
}
```

## Active room information
End point: `/room/getActiveRoomInfo`
```
{
  "room_id": "room01"
}
```

## Active rooms information
End point: `/room/getActiveRoomsInfo`
```
{}
```

## End room
End point: `/room/endRoom`
```
{
  "room_id": "room01"
}
```

## Fetch recordings
End point: `/recording/fetch`
```
{
  "room_ids": "room01",
  "from": 0,
  "limit": 20,
  "order_by": "DESC"
}
```

## Download recording token
End point: `/recording/getDownloadToken`
```
{
  "record_id": "RM_RKD4jeiFMZDS-1645753430902"
}
```
When you'll receive token during that time you'll build URL like this format:
`https://Your-Plug-N-Meet-Server.com/download/recording/<TOKEN HERE>`

## Delete recording
End point: `/recording/delete`
```
{
  "record_id": "RM_RKD4jeiFMZDS-1645753430902"
}
```