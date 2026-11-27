# prayer-times-content

Downloadable Prophet biographies for the Prayer Times app.

`prophets/` holds one file per prophet (adam.json … muhammad.json). The app downloads a biography only when
the user taps **Download**, saves it on the phone, and then reads it offline.

The app fetches them from:
`https://cdn.jsdelivr.net/gh/yarzarwin16299/prayer-times-content@main/prophets/<id>.json`

Written from the Qur'an's account, with surah:ayah references. To change a biography, edit its .json file here;
users get the new text when they tap **Re-download** (jsDelivr can take up to a day to pick up a change).
