There are two types of options:
- Initialization - These options are used when creating a new `ChatDownloader` object. All subsequent `get_chat` method calls using this object will use these options.
- Program - These options are passed to the object's `get_chat` method. These options are not shared between other calls to `get_chat`.

---

## Initialization Options

### test 1

### test 2

## Program Options

### Message groups and message types
There are two ways to specify what types of chat messages will be included:
1. Message types - The value of `message_type` for the chat object
2. Message groups - A site-specific collection of message types. One message group contains a list of message types, and each site has a number of message groups which can be used. See here[]() for message groups (and their associated message types) for the supported sites.

Please note that these two options are **mutually exclusive**. So, you are only allowed to specify one at a time.

<details>
<summary>Command-line Usage</summary>
<br>
These options are specified by a space- or comma-separated list. If you specify more than one item, enclose the argument in quotation marks.

1. Using message groups:
    ```
    chat_downloader https://www.youtube.com/watch?v=n5aQeLwwEns --message_groups "messages superchat"
    ```   

2. Using message types:
    ```
    chat_downloader https://www.youtube.com/watch?v=n5aQeLwwEns --message_types membership_item
    ```

</details>

<details>
<summary>Python Usage</summary>
<br>
These options are specified as a list of strings.

```python
from chat_downloader import ChatDownloader

downloader = ChatDownloader()

url = 'https://www.youtube.com/watch?v=n5aQeLwwEns'

# 1. Using message groups:
groups_example = downloader.get_chat(url, message_groups=['messages', 'superchat'])

# 2. Using message types:
types_example = downloader.get_chat(url, message_types=['membership_item'])
```

</details>

### test 2