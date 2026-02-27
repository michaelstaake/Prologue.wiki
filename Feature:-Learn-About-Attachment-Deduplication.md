As of version 0.0.6, Prologue automatically uses deduplication for attachments that users upload in chats. Note that attachments uploaded using previous builds of Prologue will not be deduplicated.

If you aren't familiar with the concept, deduplication uses the hash value of any file that a user uploads to the system, and if the same file already exists, it doesn't save the additional copies to the server. This reduces storage space if users upload duplicate content.

Prologue determines if content is duplicate based on the contents of the file, not the filename.

On the front end, attachments are handled identically whether or not they are "original" or "duplicate" and retain their unique attachment URLs.

In Settings > Admin > Config > Storage size, you can see how large Prologue's storage folder is, as well as how much space (in size and percentage) deduplication has saved.