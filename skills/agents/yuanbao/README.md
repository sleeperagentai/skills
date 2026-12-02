# yuanbao

Lets a Hermes agent running inside Tencent Yuanbao (元宝) group chats, called 派 (Pai), @mention members, look up group info and member lists, and send direct messages. Reach for it when the agent is connected to the Yuanbao gateway and someone in a group asks it to ping or message a person.

## Example prompts

- "帮我艾特元宝" (mention the member called 元宝 in this group)
- "给 @用户aea3 私信发一个 hello" (send a DM saying hello to 用户aea3)
- "Who owns this group, how many members does it have, and which of them are bots?"

## Example output

The agent looks up the exact nickname first, then simply replies. The gateway turns `@nickname` in the reply into a real mention.

```text
Tool call
  yb_query_group_members({ "group_code": "328306697", "action": "find",
                           "name": "元宝", "mention": true })
  -> 1 match: nickname "元宝", role yuanbao_ai

Reply sent to the group
   @元宝 你好，有人找你！
```

The other two requests map to:

```text
yb_send_dm({ "group_code": "535168412", "name": "用户aea3", "message": "hello" })
yb_query_group_info({ "group_code": "328306697" })
yb_query_group_members({ "group_code": "328306697", "action": "list_bots" })
```

`group_code` is taken from the chat id (`group:328306697` becomes `328306697`). If several members match a name, the tool returns candidates and the agent asks which one was meant.

*Illustrative sample, not a recorded run.*
