_*non-mandatory-input_

backendClientsReload()
> reloads all clients on the server

mainEvent(client|Object, userName|String)
> base function which is used for lol-rankify.

lolIgnore()
> toggle function for the !lolignore command which writes the uid followed by a string and a value to the sinusbot store.
> key: `uid_lolignoreme` value: `true` .
> if toggled removes the key & value from store.