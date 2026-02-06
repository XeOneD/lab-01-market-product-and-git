Telegram
<https://web.telegram.org/>
The messenger to connect with people. Creating content in channels.
![Telegram Component Diagram](./diagrams/out/telegram/component-diagram/Component%20Diagram.svg)
![Telegram Component Diagram code](./diagrams/src/telegram/component-diagram.puml)

Channel/Broadcast Service - managing with the channels
Message Handling Service - user get message and notification
Auth & Session Service - authorithations and online/offline information
Notification/Updates Service - updating the version of the app and goting notifications
Media & File Service - opening the photos and videos, managing the files

All these services matches in the Internal RPC

![Telegram Sequence Diagram](./diagrams/out/telegram/sequence-diagram/Sequence%20Diagram.svg)

User send the message, then while validating session we sending the request. Then we persisting the message and increment sequence.

I assume the cloud storage system implements deduplication to optimize storage costs for shared media files.
How does the data flow look like in secret chats?

Backend Team (5–8 engineers)

Mobile Team (4–6 engineers)

Web/Desktop Team (3–4 engineers)

Data/Infra Team (3–5 engineers)

Security/Compliance (2–3 specialists)

QA/Testing (3–4 engineers)

Product/Design (2–3 people)

DevOps/SRE (3–4 engineers)
