```json
{
    "display_information": {
        "name": "random-notionify-slack",
        "description": "Randomly selects a Notion article and notifies Slack at scheduled intervals.",
        "background_color": "#000000"
    },
    "features": {
        "bot_user": {
            "display_name": "random-notionify-slack",
            "always_online": false
        }
    },
    "oauth_config": {
        "scopes": {
            "bot": [
                "chat:write"
            ]
        }
    },
    "settings": {
        "org_deploy_enabled": false,
        "socket_mode_enabled": false,
        "token_rotation_enabled": false
    }
}
```