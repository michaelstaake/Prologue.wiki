API Keys allow external services to connect to a Prologue instance on a user level. They do NOT have access to system functions and can not be used to administer Prologue.

However, there are two types of API Keys:

1. Bot API Keys. These are limited in scope to specifically selected group chats, and can only create new messages (text or text+attachment). They can not read the conversation or remove anything. These allow relatively safe integration with third-party services and projects. These do not expire until you remove or regenerate them.

2. User API Keys. These have far more capability and must be kept very safe as they have full read/write access to all chats your user has access to, both private and group, and will evolve to be able to perform most other account activies as well in the future.

To manage API keys, go to Control Panel > API Keys or directly to the /apikeys page