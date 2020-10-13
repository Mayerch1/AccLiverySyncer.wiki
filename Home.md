This wiki will guide you through the usage of AccLiverySyncer


# Setup
Setting up the application takes 2 steps

* Get your DiscordId
* Set the host address

Make sure to only register once with your real Discord Id, as the server is usually hosted on small private servers with limited resources.

### Registering your Discord Id

![Copy Discord Token](https://github.com/Mayerch1/AccLiverySyncer/blob/master/wiki/CopyId.png)

1. Get your Discord Id (https://support.discord.com/hc/en-us/articles/206346498-Where-can-I-find-my-server-ID-)
2. Paste the Id into the `Discord Id` field
3. Click the `Register` Button and wait for confirmation

![Enter Discord Id](https://github.com/Mayerch1/AccLiverySyncer/blob/master/wiki/Setup_1.png)

> The server will assign you a token. Never share that token.
> Anyone with that token can upload in your name.
> You will not be able to reset that token if you loose it

### Setting the host

The host setting will decide to which server the application is connecting. Ask the mods of your league for the link you need to enter in this field.


# Downloading
To download the liveries you can 
* Select an entry in the list and `Download Selected`
* `Download All`

Keep in mind that downloading all liveries at once can take a while, before you see any results. Be patient.


Whenever an update is available, the list will show "Update available" in one of its columns. Simply repeat the download procedure for updating.
> If the local copy is newer than the remote version, the update will be aborted

![Download Page](https://github.com/Mayerch1/AccLiverySyncer/blob/master/wiki/Content.png)


# Uploading

1. Select *the folder* of the livery using the file selector. 
2. Click Upload
3. For uploading an update, repeat 1-2

![Select the folder of the livery](https://github.com/Mayerch1/AccLiverySyncer/blob/master/wiki/Upload_1.png)
![Confirm the Upload](https://github.com/Mayerch1/AccLiverySyncer/blob/master/wiki/Upload_2.png)

### Rules
* Do not upload the pre-existing liveries
* Choose a unique name (the folder name is your livery name)
* Do not upload unecessary files (only `decals.json/png` and `sponsors.json/png`)
* Compress the `*.png` files if possible

These rules aim to reduce the required bandwith of the server. As, again, the server is mostly hosted on small private servers, abuse might lead to the shutdown of the service.



# Update Application
Whenever the application detectes an update, it will show an additional `Update` Tab. There you can proceed to the download page.

You can only update your own liveries, otherwise an error is shown
![Updating a foreign livery](https://github.com/Mayerch1/AccLiverySyncer/blob/master/wiki/Upload_3.png)
